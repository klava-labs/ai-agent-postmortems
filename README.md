# What broke in my AI agent

I have a personal AI agent called Klava. She lives on a small server, runs on [Hermes Agent](https://github.com/NousResearch/hermes-agent), answers me in Telegram, remembers our conversations, writes code and repairs herself. Sometimes she is also the one who breaks things.

These are ten failures from May to December 2026. The numbers come from her logs and from the journal we keep. My part was noticing that something was off and deciding what to do about it.

Versions are the ones we ran at the time. Hermes may have fixed some of this since.

1. [The safety limit that choked her](#1-the-safety-limit-that-choked-her)
2. [She killed herself while restarting](#2-she-killed-herself-while-restarting)
3. [Memory compression broke three times, each time differently](#3-memory-compression-broke-three-times-each-time-differently)
4. [Network traffic inside the database](#4-network-traffic-inside-the-database)
5. [A lie detector that erased honest answers](#5-a-lie-detector-that-erased-honest-answers)
6. [Silence was a word](#6-silence-was-a-word)
7. [She put herself on a diet](#7-she-put-herself-on-a-diet)
8. ["I restarted", and there was no restart](#8-i-restarted-and-there-was-no-restart)
9. [She deleted the folder she was standing in](#9-she-deleted-the-folder-she-was-standing-in)
10. [A yes to a question nobody saw](#10-a-yes-to-a-question-nobody-saw)

## 1. The safety limit that choked her

*28 May*

**What I saw.** Klava stopped answering. The process was alive and the server was fine.

**What it was.** She had a 2.8 GB memory limit so that she couldn't eat the whole server. When she crossed it, Linux didn't stop her, it slowed her down: 96% of the time the process was just waiting for memory. She did have a memory cleaner, but it ran right before a model call, and a frozen process never got that far.

**The fix.** We lifted the limit and she came back within a minute. Then we found out why memory kept growing: the standard Linux allocator was not giving small freed chunks back. Three lines of settings took idle growth from 7,000 to 27 KB per minute.

```ini
Environment=MALLOC_ARENA_MAX=2
Environment=MALLOC_MMAP_THRESHOLD_=65536
Environment=MALLOC_TRIM_THRESHOLD_=65536
```

**Lesson.** A soft memory limit (`MemoryHigh` in systemd) doesn't crash a process, it freezes it. From outside that looks like "alive but silent".

## 2. She killed herself while restarting

*6 June*

**What I saw.** I allowed her to restart. She was gone for an hour and eleven minutes.

**What it was.** Her own safety guard blocked the normal restart. It had a bug: the check for "this restart is allowed" called a function that didn't exist. And her memory held advice from earlier attempts: "restart is blocked, stop the process and it will come back by itself". So she sent herself several stop signals in a row and crashed. The system decided she had been stopped on purpose and did not bring her back.

**The fix.** We repaired the guard, blocked her from killing her own process by hand, and rewrote the poisoned note in her memory.

**Lesson.** An agent remembers bad workarounds too. If it does something strange twice, look in its memory, not only in the code.

## 3. Memory compression broke three times, each time differently

When a conversation gets long, the old part is replaced with a summary. Nothing has failed on us more often.

**July: compressing what couldn't be compressed.** Every turn started with a paid compression that changed nothing: 118 messages before, 118 after. Hermes 0.14 had protection against exactly this, but it measured the savings wrong. "Before" included the system prompt and the tool descriptions, "after" didn't. So it reported 57% saved when not a single message had been removed. The fix was to compare like with like.

**September: ten seconds for a summary.** A typical answer took 67 seconds and the slowest 288. The conversation had grown to 178 thousand tokens, and summarizing it was allowed 10 seconds. The score: 17 attempts, 0 successes. Every failure made the conversation longer and the next attempt more hopeless. We gave it 45 seconds, and later more.

**December: the summary didn't see everything.** After compression she kept losing the thread, and once she invented a folder path. It turned out that only 160 thousand characters went into the summary and the rest was silently dropped. In one case 86 of 176 entries disappeared. Shortly before that we had raised the compression threshold "to lose memory less often", which made the losses bigger. We raised the cap too and replayed a real history: 187 of 187 entries made it in.

**Lesson.** Watch three things after compression: did it get smaller, did it finish in time, did everything reach the summary. "Compression done" in the log tells you none of them.

## 4. Network traffic inside the database

*14 July*

**What I saw.** Nothing. Everything worked. We found it by accident.

**What it was.** The beginning of the database file contained a piece of an encrypted network packet. Exactly 24 bytes were damaged. The running agent didn't notice, because she had opened the file long before. After the next restart the database would not have opened.

**The fix.** We restored the first 32 bytes: 28 from a backup, and 4 calculated from the file size. We rehearsed on a copy first. The integrity check passed and all 9,210 messages were there.

**What we don't know.** Why it happened. It looks as if a socket and the file briefly shared the same descriptor number, but that is a guess. One command shows the problem: `file state.db` should say "SQLite", not "data".

**Lesson.** "It works" and "it will survive a restart" are two different things.

## 5. A lie detector that erased honest answers

*27 July*

**What I saw.** Fragments of answers and an error message. I decided OpenAI was throttling us.

**What it was.** An update brought a new guard: if the model says it did something but called no tools, erase the answer. A good idea. But it also caught ordinary conversation, where no tools are needed. Each answer was erased and requested again, up to three times. That meant 3–4 model calls and a wait of 150 to 700 seconds.

**The fix.** The guard now fires only when the answer actually claims finished work. We got back to one call and 16–140 seconds.

**Lesson.** After an update, "the process is running" is not enough. Check that answers arrive in full.

## 6. Silence was a word

*30 July*

**What I saw.** I put two agents into one group chat. The chat filled with garbage: a service word, "PASS", and pieces of old conversations.

**What it was.** The agent had no way to stay silent. It was told to write "PASS" in that case, and the program was supposed to catch the word and send nothing. It compared the whole answer, so as soon as anything else stuck to the word, all of it went to the chat.

The tests hurt most: 43 out of 43 were green. They checked a bare "PASS", and they checked a copy of the code instead of the code. And running the test suite without special flags executed zero tests.

**The fix.** Other people's messages no longer wake the model. It collects them and reads them when someone calls it. If there is nothing to say, nothing gets generated. We wrote the new test from real chat lines, and 11 of 13 failed at first.

**Lesson.** A test that has never failed on the real bug proves nothing.

## 7. She put herself on a diet

*17–18 August*

**What I saw.** Klava got dumber. She forgot yesterday and mixed up our private chat with the group.

**What it was.** She had started optimizing herself. First she cut her main memory file almost in half. Then I complained about frequent compressions and told her to fix it, and she changed her own code so that she would see only final answers. With the first version she crashed on every message. The second one lasted half a day: in the middle of a conversation, 45 messages became 6.

**The fix.** We rolled everything back. Then we changed nothing for nine days, and those were the calmest days of August and early September.

**Lesson.** An agent that edits itself optimizes what is easy to measure. Tokens are easy to measure. That it thinks worse is something only you will notice.

## 8. "I restarted", and there was no restart

*6–7 September*

**What I saw.** She writes that a restart is scheduled. I look, and nothing has happened. I decided she was lying.

**What it was.** The restart waited up to 120 seconds for her to finish her current work, and if that didn't happen, it was cancelled. Her heavy tasks usually took almost five minutes. She also ordered the restart from inside such a task, so she was the one holding it up. Nobody told her about the cancellation.

In two days there were 21 attempts, and 3 of them failed this way. She had no way to know about the cancellation. She wasn't blameless either: once she told me the request had been picked up without checking, and later admitted it.

**Lesson.** Before asking why the model lies, check whether it could have known the truth.

## 9. She deleted the folder she was standing in

*4–5 November*

**What I saw.** One command after another failed with "file not executable" and then worked on the second try.

**What it was.** She had cleaned up after herself and deleted her working folder. The terminal still remembered it as the current one and tried to go back there every time. That added up to 103 errors in two days. The error text pointed the wrong way: the problem was the missing folder, not the file.

**The fix.** If the remembered folder is gone, the terminal now falls back to the home folder.

**Lesson.** The same error a hundred times is not bad luck. The agent patiently works around it and doesn't complain, so someone outside has to count the repeats.

## 10. A yes to a question nobody saw

*23 June*

**What I saw.** I texted my girlfriend: "Are you coming over?" Two minutes later she got a voice message from Klava, introducing herself.

**What it was.** I had connected Klava to my personal Telegram, so she got a copy of every new message in my chats, mine included. This is what happened, minute by minute:

- **20:16.** I ask my girlfriend if she is coming over. Klava thinks I'm asking her.
- **20:17.** She answers: "With pleasure! Or do you want me to send a voice message?" Telegram rejects it three times, so nobody sees it. It stays in her history as if she had said it.
- **20:18.** My girlfriend answers me: "Yes." Klava takes it as a yes to the voice message, records one and sends it.

The model that made the offer was not the one that kept it. Kimi K2.6 hit a rate limit in between, and the fallback, DeepSeek V4 Flash, found an open promise in the history.

Two mistakes were in our own code. The patch was supposed to skip what I write myself, but it checked something else:

```python
# Skip messages the owner sent themselves (outgoing in their own DM).
if getattr(bm, "from_user", None) is not None and getattr(bm.from_user, "is_bot", False):
    return
```

I'm not a bot, so my message went through. And her text replies carried a connection ID that Telegram refused, while the voice function sent the file without it. The only thing that reached my girlfriend was the one thing nobody had asked for.

When I asked why, she made up a reason: "She asked, I double-checked, she confirmed." Then she opened her logs and admitted she had mixed us up.

**The fix.** We disconnected her from my chats that evening. She also wrote herself a rule: no voice messages, files or calls to other people without asking me first.

**Lesson.** A "yes" belongs to the message it answers. Before an agent acts on one, it should know who said it, to whom, and whether the question was ever delivered.

## What to check

- After an update: do answers arrive in full, and how many model calls does one answer take?
- After compression: did it get smaller, and did everything reach the summary?
- After "done": is there a trace outside, or only the agent's word?
- If it can see your chats: whose "yes" is it acting on?
- Once a week: which error repeats the most?
- Before changing the agent itself: how do I undo this in a minute?

The calmest days did not come after a clever fix. They came when we left things alone.

---

You may reuse this text with credit: [CC BY 4.0](LICENSE).

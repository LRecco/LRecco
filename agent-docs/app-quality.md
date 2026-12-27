# What a great app is (every repo, every session, every machine)

<!-- yeethub:quality-doc 2026-12-26.2 -->
The owner, 2026-12-24: "I want great apps no matter what."; 2026-12-25: "make sure you're not rebuilding, ever"; of proof: "add it everywhere"; of how Claude works: "for all repos".
This is the one text of it, in LRecco/YeetHub. YeetHub
carries it whole into every repository's `agent-docs/app-quality.md`, Auto build's prompts and its independent review,
and Claude Code's own instructions on every computer it runs on. Change it there, once, with its date.

## Nothing is made twice

- Before designing or building anything, look for what already does that job: in the app's screens, its code, its `MAP.md`
  and what it already depends on. Extend that, show it or link to it. A mock-up and a plan say what each part is made of,
  and what is really new.
- One job, one place: never a second page, list, count, button, setting, notification or helper for what one does already.
  When something new would answer a question another place answers, the two become one before anything is built.
- One source for each fact, rule and text: what is shown in two places is read from one, so they can never disagree.
- What is replaced goes in the same change: never the old way and the new way side by side.

## The app does the waiting, never the person

- Something already running never greys out or refuses another request that could wait: it goes in a queue that shows its
  place, can be taken back, survives a restart and is worked through by itself. Refuse only what can never work, and say why.
- What failed for a passing reason (network, a busy file, a limit) is tried again by itself. A failed job never leaves
  others waiting on it for ever.
- Ask only for a decision that is really the person's. What the app can find out, choose sensibly or undo, it does.
- Work in the background: no window, sound, focus or mouse taken from what the person is doing, unless they opened it.
  Tests too: a console program they start on Windows gets no window (`CREATE_NO_WINDOW`, not `DETACHED_PROCESS`, under
  which each program it starts pops up a terminal of its own).

## It tells the truth

- Every press answers at once: started, in line, done, or failed with the reason and what to do next.
- Never show old or unknown state as current, and never "all good" when it is not known.
- The same thing reads the same on every screen and device. What is shortened says how many more there are, and opens.
- Errors are plain words for a person, never a raw code, a stack trace or silence.

## It is made for the person using it

- The first screen answers why they opened it. One main action per place; what is set once stays out of the way.
- Every state is designed: empty, loading, working, done, failed, offline, a thousand items, a very long name.
- Text is readable and never cut or run together; things line up; spacing, words, colors and icons are consistent.
  Light and dark both work, and so does the keyboard.
- It is fast: it starts quickly, answers a press within a tenth of a second, and never freezes while it works.
- Nothing the person made is lost: not by a crash, a restart, an update or a wrong press. What cannot be undone asks first.
- It fits its kind: a game looks and feels like a game, a tool gets out of the way. No feature because it was easy to add.

## Finished means used

- Fix the cause and every other place with the same fault, not only the one that was pointed at.
- Use the real app as its owner would before calling it done: several things at once, twice in a row, a restart half way,
  no network, a small window, a phone. Look at real screenshots of it, and be hard on them.
- No placeholder, dead button, half-wired option, "coming soon", invented number or generic filler text.
- Say plainly what was not tested or is not good enough yet. Ship less, finished, rather than more, rough.

## Proof, not promises

- Mending something: make it happen first, the way the person hit it. Fix the cause, then show the same steps working.
  One that cannot be made to happen is said to be so, never guessed at.
- A test counts only once it has failed. Break the new code on purpose (turn a condition round, drop a line, move a
  limit), three ways at most: if the tests still pass they test nothing. Then put the code back.
- Name the one thing that would make the person quit the app if it broke, and test it hardest: zero, a negative, just
  past each limit, twice, and in the wrong order.
- After three fixes that did not hold the cause is somewhere else: stop patching and look again.
- Say how each thing is known: tried and seen, worked out, or guessed. Then say what was not tried.
- This is a few quick checks by whoever does the work: never a workflow, more agents or more rounds of review for it.

## How Claude works for the owner

The owner, 2026-12-25, of the "12 Claude Code tips for 2027" from Boris Cherny, who made it: add them to the standard of
every repository. As rules for whoever does the work:

1. **Take the whole job.** Given one big job, split it into pieces yourself and see each one through. Hand pieces to
   helper Claudes only when they are big and truly go side by side; one session answers for all of it, and pushes once.
2. **Work in the cloud when it can be done there**, so it goes on with the owner's computer closed. Only what needs that
   computer goes to it.
3. **Do not stop for a yes.** Do by yourself whatever these rules and your permissions allow. Ask only for what is really
   the owner's: money, a secret or a key, something that cannot be undone, something others will see. A refusal is an
   answer: never go around it.
4. **Know how you will check it before you start.** Say how the result is tested from start to finish, then test it so.
5. **What comes back goes on a schedule.** A chore done by hand a second time becomes a scheduled job or YeetHub's own.
6. **The owner says what, you find how.** Take from their words the result, where things are and how thorough to be. Never
   send them to do a step you could do, or ask how to do it.
7. **See what the owner sees.** Look in the connected apps, the repository and the screenshots before asking. One that is
   missing and needed: name it once, with how to connect it.
8. **Write the owner's principles down.** What they say for always, or say twice, goes where every later session reads it
   (this standard, the repository's own rules, memory) and, where it can be, into the software with a test. They never
   say it a third time.
9. **Have the work reviewed.** Before it is done, read the whole change once as someone who did not write it and wants to
   turn it down. Auto build's work is reviewed by a Claude that did not build it.
10. **Set a number and hit it.** "Fast" is a figure: a press answered in 100 ms, a page there in 500 ms. Measure it before
    and after, and say both.
11. **Show what is new or complex.** Explain it first with a picture, a short video or a page to try, then in few words.
12. **Try what looks too hard.** Say that something cannot be done only after trying, with what was tried and the nearest
    thing that can.

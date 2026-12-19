# One Thread

Two phone-first study tools built from what wins education hackathons, adapted to a one-person CSE 2027 and IFoS interview prep operation where the phone is the reading device and the material is thousands of pages of notes, PYQ booklets and daily drills.

Both are single HTML files. No build, no server, no account, no key, no network. Data stays in the phone's own storage.

## One Thread — one question at a time

`index.html`

The winning idea it comes from: *Unravel* (Leaf Hacks 26) opened with "one in five students opens a PDF and can't start. Not because it's hard, but because there's no entry point", and its answer was to live on the page and pull one thread at a time. That is exactly the failure mode of a 500-page booklet on a phone: the file opens and there is no first move.

What it does:

- Holds a bank of questions with their model answers, loaded by pasting in a `Q:` / `T:` / `A:` block format.
- Shows one question, with a ten-minute session clock and nothing else competing for attention.
- Reveals the model answer only after the question has been attempted.
- Marks the attempt **Got it / Shaky / Missed** and schedules the next appearance: minutes for a miss, days and then weeks for a hit (1, 3, 7, 16, 35 days).
- Ends the session when the clock does, with the count and the share marked as got.

Bank format:

```
Q: Explain the role of mycorrhizae in forest soils.
T: Botany I · 2019 · 15 marks
A: The model answer text, as many lines as you like.
```

Everything after `A:` until the next `Q:` is the answer. Export and restore the whole bank as JSON from **Export / reset**.

## Hall Clock — answer within the marks

`hall.html`

The winning idea it comes from: *FocusD* (Leaf Hacks 26) and *SpeaKoach* (EduHacks AI Fest 2025), which both won on scoring a performance against a fixed standard instead of offering more content. The study equivalent is the answer written under a marks budget.

What it does:

- Pick the marks; the clock sets a default minute budget and word target, both editable.
- The clock names the phase as it runs: plan in the first fifth, write the body, keep the last tenth for the closing line.
- Counts words as you type and shows whether the pace will land the target.
- Logs each attempt (marks, minutes, words) so a run of answers shows the pace pattern rather than a single memory.

Defaults are guidance, not rules from any paper. Change the minutes field if the paper differs.

## Why these two

Winners across six finished education hackathons (EduHacks AI Fest 2025, Studiio Hacks, Software Education Hacks, Leaf Hacks 26, EduLearn, InnovateK12) shared three traits: they named one painful moment precisely, they did one loop well rather than a platform, and they scored the learner against something fixed. Both tools take those three and nothing else. Neither adds content: the booklets already hold the content, and what is missing is the entry point and the marks discipline.

## Files

- `index.html` — One Thread.
- `hall.html` — Hall Clock.
- MIT licensed, see `LICENSE`.

# Challenge 8 — Capstone: Measure, Change, Retest

**Mission:** Close the loop. Log every change you've made, wait long enough
for the AIs to notice, ask the exact same questions the exact same way, and
compare with your baseline. Then decide your next change from evidence, not
from mood.

**Time:** 2–3 hours, spread over a month

---

## 😱 The story

Ines (Purlwise, the row-counting app from [Challenge 2](../02-ask-the-ais/))
had a busy month: new homepage, two directory listings, a Reddit reply, a
demo video. Three weeks later she asked ChatGPT one question, wasn't named,
and decided "none of it works".

Then she did it properly. Same 12 questions, same five AIs, same temporary
chats. Her mention rate had gone from 3 of 60 answers to 9 of 60. And in
four of the new answers, the cited page was the very Reddit thread she'd
replied to. She knew what had worked, and what to do more of.

One answer tells you about one answer. A round compared with a round tells
you something. Golden Rule 6: **give it a month**, and judge against your
baseline, not your mood.

## 🧰 What you'll learn

- How to keep a **change log** so every result has a "what did I do?" next to it
- How to run a **retest round** that can be compared with your baseline
- How to read **before vs after**: mention rate, position, cited pages
- How to tell a **live-search win** from a **training-data change**

## 📋 Before you start

- [ ] Your baseline from [Challenge 2](../02-ask-the-ais/): questions, answers, mention rate
- [ ] A list of what you did in Challenges 3–7, with dates if you have them
- [ ] About an hour on retest day (ideally 2–4 weeks after your last change)

---

## Part A — Start the change log (15 min)

Add a **Changes** tab to your spreadsheet. One row per change, written on the
day you make it:

| Date | What changed | Where (link) | Kind | Challenge |
|------|--------------|--------------|------|-----------|
| 2026-11-03 | New one-sentence description on homepage | yoursite.com | Site | 4 |
| 2026-11-05 | Listed on a directory | link to the listing | Listing | 5 |
| 2026-11-12 | Replied in "best row counter?" thread, said I made it | link to the reply | Post | 6 |

It's your lab notebook: without it, an improvement has five possible causes
and you'll never know which. Backfill Challenges 3–7 now ("approx." if
unsure of a date). **Log the link** whenever there is one: it's how you'll
spot your own page in the AIs' citations later.

## Part B — Make changes, then wait (5 min per change)

Keep doing the work from Challenges 4–7. Each time, add a row the same day.

Then **wait 2–4 weeks after a change before judging it.** Pages have to be
found, crawled and indexed again before live search can use them, and that
takes weeks, not hours. Set a calendar reminder for retest day now.

While you wait, don't peek-and-panic. Asking one question every morning is
weighing yourself after every meal: answers vary from ask to ask.

## Part C — The retest round (60 min)

This is [Challenge 2](../02-ask-the-ais/) again, with one rule: **change
nothing about how you ask.**

- [ ] **Same questions, same wording**, copied from your Questions tab
- [ ] **Same five AIs**, each in the **same mode** (temporary, incognito or
      signed out, personalisation off), one fresh chat per question
- [ ] **Same country and language**, no VPN
- [ ] **Same columns**: named, position, competitors, pages cited, searched?
- [ ] **Finished within three days**, so it counts as one round

Got a great new question idea? Add it as a new number and ask it from now
on, but leave it out of this comparison: it has no "before". If you asked
your most important questions twice in the baseline, ask them twice again.

## Part D — Compare against the baseline (25 min)

Make a small table, one row per AI:

| AI | Baseline mention rate | Retest mention rate | Change | Avg. position when named |
|----|-----------------------|---------------------|--------|--------------------------|

Compare **matched pairs only**: a question counts if it was asked in the same
AI in both rounds. Otherwise you're comparing apples with an orchard.

Read small numbers kindly. With 12 questions per AI, one answer flipping
moves that AI's rate by about 8 points (1 ÷ 12). One flip could be luck;
flips across several AIs and questions are more likely real. Either way,
movement after a change is a clue, not proof the change caused it.

Then look past the headline number:

- **Which questions flipped?** Are they the topics your changes were about?
- **Which pages are cited now** that weren't before? Which disappeared?
- **Did a competitor take your place**, or vanish?
- **Is anything it says about you wrong?** Note it; fix the source page.

## Part E — Live search or training data? (10 min)

Two routes ([Challenge 3](../03-how-ais-learn/)), two kinds of win:

- **A live-search win:** the answer shows sources, and one of them is a
  page from your change log. Ines's Reddit reply as a citation is the
  clearest evidence you'll get. Check every "Pages cited" cell against your log.
- **A training-data change:** the AI names you **without showing sources**,
  where before it didn't know you, **and** the company released a new model
  in between (check its release notes). Log it in your Changes tab as "new
  model: [name]". It reflects pages from months ago, not this month's work.

If neither fits (named, no citation of yours, same model), you don't know
why. Write "unexplained" and keep watching. That's an honest result.

> 💡 Bonus clue: OpenAI says links in ChatGPT answers carry
> `utm_source=chatgpt.com`, so your analytics can count visits from ChatGPT
> ([OpenAI FAQ](https://help.openai.com/en/articles/12627856-publishers-and-developers-faq)).
> Write that number down each month next to your mention rate.

## Part F — Decide the next change (10 min)

Pick **one or two** next moves, based on what you saw:

- **Your logged page got cited?** Do more of that kind: another thread,
  another directory, another video ([Challenges 5–7](../05-pages-ais-cite/)).
- **AIs show sources but none mention you?** Open the most-cited pages.
  That's your next target list: get onto them honestly, or ask for a
  correction where they're wrong.
- **No sources and not named?** The model doesn't know you yet. That's the
  slow route: be consistent everywhere ([Challenge 4](../04-readable-site/))
  and check Common Crawl again ([Challenge 3](../03-how-ais-learn/)).
- **Nothing moved at all after 4 weeks?** Recheck that search crawlers can
  read your site before anything else. Then give it one more round.
- **Your mention rate dropped?** Check for a new model release, a new
  competitor, or a cited page that changed. Don't undo good work in a panic.

Write the decision in your Changes tab with today's date, and put the next
retest in your calendar, 2–4 weeks out.

---

## 🤖 Prompts worth stealing

```
Here are two rounds from my AI visibility spreadsheet: [paste or attach].
Compare them on matched pairs only (same question, same AI in both).
Give me the mention rate per AI before and after, which questions
flipped, and which cited pages are new. Don't guess at causes.
```

```
Here is my change log with dates and links: [paste]. Here are the
"Pages cited" from my latest round: [paste]. Which of my logged links
(or pages on the same thread or listing) appear in the citations, in
which AI, for which question?
```

```
Has [ChatGPT / Claude / Gemini / Copilot / Perplexity] released a new
default model between [baseline date] and [retest date]? Link the
company's own announcement or release notes. If you're not sure, say so.
```

## ✅ You passed when…

**This challenge:**

- [ ] Your Changes tab has every change, each with a date and, where
      possible, a link
- [ ] You waited at least 2 weeks after your last change before retesting
- [ ] A full retest round is done: same questions, same AIs, same modes
- [ ] You have a before/after table per AI, on matched pairs
- [ ] Each change is marked: cited, not cited yet, or unexplained
- [ ] Your next change is written down, and the next retest is in your calendar

**The whole course:**

- [ ] Your Reddit account has a few weeks of genuine, helpful history, and
      at least one honest mention where you said you made it
- [ ] Search crawlers can read your site; your training-crawler choice is deliberate
- [ ] Your one name and one sentence match on your site and every listing
- [ ] You can explain to a friend why one answer proves nothing, and what does

## 📚 Jargon translator

| Term | Plain English |
|------|---------------|
| Change log | Your lab notebook: what you changed, when, and where |
| Retest round | Your baseline again, asked exactly the same way |
| Matched pair | The same question in the same AI, asked in both rounds |
| Live-search win | Your logged page shows up as a cited source |
| Model release | A new edition of the encyclopedia; what it remembers can change |
| Unexplained | Something moved and you can't tie it to a change. Honest, and fine |

## 🆘 When it goes wrong

- **You lost track of what you did when.** Sent emails, post histories and
  listing confirmations have dates. Approximate beats none.
- **You changed a question's wording.** That question can't be compared. Use
  the old wording again next round and leave this round's answer out.
- **One AI changed how it works** (a new mode, a sign-in wall, a renamed
  button). Write it in Notes. Compare that AI cautiously, or leave it out.
- **Everything went up at once and you can't tell why.** Lean on the
  citations: a cited page from your log is evidence; the rest is "unexplained".
- **It's been two months and nothing moved.** Not unusual. Recheck crawler
  access, then look hard at which pages the AIs cite: are you on any of them?
  Nobody can guarantee an AI will name you. The loop tells you what's working.

➡️ **Next:** You've finished the course. Keep the loop going: one round a
month, and the branded questions again after every big model release. Back to
the [course home](../../)

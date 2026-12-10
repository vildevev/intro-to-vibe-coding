# Challenge 2 — Ask the AIs About You

**Mission:** Before you change anything, write down what the AIs say today.
Ask five assistants the questions your buyers really ask, the way a stranger
would ask them, and record who gets named. This is your baseline: the "before"
photo every later challenge is measured against.

**Time:** ~60 minutes

---

## 😱 The story

Ines makes Purlwise, a small app that counts rows for knitters. One evening
she asked ChatGPT "what's the best app for counting knitting rows?" and there
it was: Purlwise, first in the list. She celebrated in the group chat.

Her friend asked the same question on her own phone. Purlwise wasn't in the
answer at all. Neither was it when Ines tried again in a fresh, private chat.
The first answer had been talking to *her*: ChatGPT remembered weeks of her
chats about her own app. It was a mirror, not a window.

Strangers don't get your memories. So this challenge has one strict rule:
ask the way a stranger would, then write it all down, so that in a month you
can tell a real change from a lucky day. That's Golden Rule 1: **measure
before you change anything.**

## 🧰 What you'll learn

- How to write 10–15 questions a real buyer would ask, branded and unbranded
- How to ask each AI **without personalisation**, so you see what strangers see
- How to tell an answer from **training data** (memory) from one from **live
  search** (it looked things up and shows its sources)
- How to record a round in a spreadsheet and work out your **mention rate**

## 📋 Before you start

- [ ] Your product's name, and the names of 3–5 competitors you know about
- [ ] A spreadsheet (Google Sheets is fine) with two tabs: **Answers** and **Questions**
- [ ] Access to ChatGPT, Claude, Gemini, Perplexity and Copilot (free tiers are fine)
- [ ] A browser that can open a private window (Chrome: Incognito; Safari: Private)
- [ ] Your Reddit karma clock already running ([Challenge 1](../01-reddit-karma/))

---

## Part A — Write the questions a buyer would ask (15 min)

Think of someone who has never heard of you and has the problem you solve.
What would they type? Write **10–15 questions** in your **Questions** tab, and
number them. Mix two kinds:

- **Unbranded (most of them, 8–12).** They don't contain your name: *"What's a
  good app for counting knitting rows?"*, *"Best free row counter for
  crochet?"*, *"How do I keep track of rows when knitting a sweater?"* These
  tell you whether an AI **thinks of you** when you aren't mentioned.
- **Branded (2–3).** *"What is Purlwise?"*, *"Is Purlwise any good?"*,
  *"Purlwise vs [a competitor]"* (use a real rival's name). These tell you what
  the AI **knows about you** and whether it gets the facts right.

Write them the way people talk, not the way marketers write. If you can't
think of 10, ask your AI assistant (prompt below) and then cross out every
question a real person wouldn't ask.

> 💡 **Freeze the wording now.** From today on, these exact questions, word
> for word, are your test. Changing one word ("good" → "best") can change
> the answer, and then you're measuring the wording, not yourself.

## Part B — Make each AI treat you like a stranger (10 min)

A personalised answer is like asking your mum if your cooking is good:
kind, sincere, and useless for predicting the restaurant review. Most
assistants now remember you (memory, chat history, custom instructions,
connected apps). Switch all of that off, per AI:

| AI | How to ask like a stranger (names as of late 2026) |
|----|----------------------------------------------------|
| **ChatGPT** | Start a **Temporary Chat** (top right), then set it to **Unpersonalized** before your first message. OpenAI's help page says only personalized Temporary Chats use memory and custom instructions. Signed out works too. |
| **Claude** | Start an **incognito chat** (the ghost icon, top right of a new chat). It skips memory, but Anthropic says your **profile preferences and styles still apply**: clear them in Settings first, and disconnect any connectors. |
| **Gemini** | Signed out, in a private browser window. Signed in, use a **Temporary Chat**, which Google says isn't used to personalise Gemini. |
| **Perplexity** | Signed out, in a private browser window, or switch to **Incognito** from your profile menu. |
| **Copilot** | It now asks you to sign in. In **Settings → Personalization**, turn off every switch that ties answers to you (late 2026: Customize Copilot, Saved memories, Chat history, One shared experience), then use a **Temporary chat** for every question. |

Products rename these buttons often. If a name above doesn't match what
you see, search the product's own help centre for "temporary chat" or
"incognito", and write in your sheet which mode you used.

Two more habits keep the round honest:

1. **A fresh chat for every question.** Earlier questions in the same chat
   colour the next answer.
2. **Same country, same language, every time.** Answers differ by place.
   Turn off any VPN.

## Part C — Ask, and write everything down (25 min)

In the **Answers** tab, make these columns:

| Date | AI | Mode | Q# | Named? | Position | Competitors named | Pages cited | Searched? | Notes |
|------|----|------|----|--------|----------|-------------------|-------------|-----------|-------|

Now ask every question in every AI, one fresh chat each, and fill in a row
per answer:

- **Named?** Yes or No. Count only your product's name, not "apps like yours".
- **Position.** If the answer is a numbered or bulleted list, which place are
  you? 1, 2, 3… If you're named without a list, write "no list".
- **Competitors named.** Every rival in the answer, in order.
- **Pages cited.** Paste the links the answer shows as sources (Reddit
  threads, "best apps" articles, app-store pages, YouTube…). These are gold
  for [Challenge 5](../05-pages-ais-cite/).
- **Searched?** Yes if the answer shows sources or links, No if it doesn't
  (see Part D).
- **Notes.** Anything wrong it said about you: old price, wrong features.

Fifteen questions in five AIs is 75 answers. If that's more than one
sitting, finish the round **within three days**, so it still counts as one
round. Ask your assistant to set up the sheet for you (prompt below).

## Part D — Read your baseline (10 min)

**Mention rate** is the one number to watch:

> **Mention rate = answers that name you ÷ all answers**

Example: 75 answers, 6 name Purlwise → 6 ÷ 75 = **8%**. Work it out per AI
too (ChatGPT 3 of 15, Claude 0 of 15…). A low number today is normal and
fine. It's a starting line, not a grade.

Then look at **how** each answer was made. An AI knows about you in two ways:

- **Training data — its memory.** What the model read before it was
  released, frozen at a cutoff date. Like a printed encyclopedia: it changes
  only when a new edition (a new model) comes out. These answers usually
  show **no sources**.
- **Live search — looking it up now.** For many questions the assistant
  searches the web, reads a few pages and answers from them. These answers
  usually show **sources or links**, and those links are the pages it
  trusted. Perplexity is built around search, so expect sources on nearly
  every answer.

This tells you where to work. Not named, and no sources? The model doesn't
remember you, and the slow route ([Challenge 3](../03-how-ais-learn/))
matters. Not named, but sources shown? Look at the cited pages: you aren't
on them yet. That's the faster route (Challenges 5–7).

One honest warning: answers vary from one ask to the next, even with
identical wording. One answer proves nothing. That's why you keep a whole
round, and why [Challenge 8](../08-capstone/) compares round against round.

---

## 🤖 Prompts worth stealing

Ask these in your normal AI assistant, not in the test chats.

```
I make [product], which [one sentence: what it does, for whom].
Write 15 questions a buyer who has never heard of us would type into
ChatGPT: 12 that don't mention our name, 3 that do. Write them the way
real people talk. Don't use marketing words. Number them.
```

```
Create a Google Sheets layout for an AI visibility baseline.
Tab "Answers" with columns: Date, AI, Mode, Q#, Named?, Position,
Competitors named, Pages cited, Searched?, Notes.
Tab "Questions" with columns: Q#, Question, Branded?
Add a small summary that shows the mention rate (Named? = Yes ÷ all
rows) overall and per AI. Tell me exactly where to click to build it.
```

```
Here are the "Pages cited" from my baseline: [paste]. Group them by
website, count how often each site appears, and tell me which kind of
page each is (forum thread, list article, app store, video, review site).
```

## ✅ You passed when…

- [ ] You have 10–15 numbered questions, mostly unbranded, frozen word for word
- [ ] Every question was asked in all five AIs, each in a fresh chat with
      personalisation off, within three days
- [ ] Each answer has a row: named or not, position, competitors, cited
      pages, searched or not, and the date
- [ ] You know your overall mention rate and the rate per AI
- [ ] You can point at one answer that came from training data and one that
      came from live search, and say how you can tell

## 📚 Jargon translator

| Term | Plain English |
|------|---------------|
| Baseline | Your "before" photo. Everything later is compared to it |
| Branded / unbranded question | Mentions your name / doesn't. Unbranded shows if an AI thinks of you unprompted |
| Personalisation | The AI using your memory, history and settings: a mirror, not a window |
| Temporary / incognito chat | A chat the AI doesn't remember and (if set up right) doesn't personalise |
| Training data | What the model read before release: a printed encyclopedia, updated only by a new edition |
| Live search | The AI looking pages up while it answers, then showing them as sources |
| Citation / cited page | A page the answer links to as its source |
| Mention rate | Answers that name you ÷ all answers |
| Round | One full pass: every question, every AI, within a few days |

## 🆘 When it goes wrong

- **"It names me everywhere!"** Check the mode. Is memory really off? Is it
  a fresh chat? Try one question on a friend's phone. If they don't get
  you, your answers were personalised: redo them.
- **An AI won't let you switch personalisation off, or you can't find the
  button.** Don't fake it. Skip that AI, write "not asked: couldn't
  depersonalise" in Notes, and ask it once you've found the setting.
- **The same question gives a different answer every time.** Normal. Record
  the first answer in a fresh chat and move on. If you have time, ask your
  most important 3 questions twice and record both.
- **You're tempted to tweak a question that "doesn't work".** Add a new
  numbered question instead. Never edit an old one, or your baseline breaks.
- **75 answers feels endless.** Do the 10 most important questions today
  and the rest within three days. Don't drop an AI just to save time: a round
  with a missing AI can't be compared with a full one later.

➡️ **Next:** [Challenge 3 — How the AIs Learn About You](../03-how-ais-learn/)

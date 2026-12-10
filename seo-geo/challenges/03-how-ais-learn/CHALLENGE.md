# Challenge 3 — How the AIs Learn About You

**Mission:** Find out which AI crawlers can read your site, decide which you
want, and unlock the door if it's locked by accident. Then check whether
you're in Common Crawl, the public copy of the web training sets use.

**Time:** ~45 minutes

---

## 😱 The story

Sam repairs bikes and takes bookings on a one-page site called Spokeday. His
[Challenge 2](../02-ask-the-ais/) baseline was zero: no AI named him, not
even for "bike repair in [his town]". He assumed they hadn't noticed him yet.

Then he read his robots.txt, the little file that tells crawlers where they
may go. It said `Disallow: /` for everyone, left over from a template. And
in Cloudflare, a "block AI bots" setting he'd switched on because it sounded
safe. A "closed" sign on the door and a bouncer turning the AIs away.

Nothing here makes an AI name you. But a locked door makes the rest of this
course pointless.

## 🧰 What you'll learn

- The crawler names in robots.txt: which feed **training data** (slow,
  months) and which feed **live search** (faster, weeks)
- How a CDN like Cloudflare can block AI crawlers **before** robots.txt is read
- How to check whether your site is in the latest **Common Crawl**
- Why you never write your own Wikipedia page, and what else doesn't help

## 📋 Before you start

- [ ] Your baseline spreadsheet from [Challenge 2](../02-ask-the-ais/)
- [ ] A login to wherever your site is built or hosted, and to Cloudflare if you use it
- [ ] Your AI coding assistant, if your site is code you or an AI wrote

---

## Part A — Two ways an AI learns about you (5 min)

**Training data** is the model's memory: a huge copy of the web, read up to
a **cutoff date**, then frozen. A printed encyclopedia: it learns nothing new
until the next edition. Claude Opus 5.5 has a June 2026 cutoff and a system
card dated September 22, 2026; GPT-6.2 Sol's cutoff is June 1, 2026
([Anthropic](https://platform.claude.com/docs/en/models/overview),
[OpenAI](https://developers.openai.com/api/docs/models/gpt-6.2-sol)). A new
model is months behind the day it ships.

**Live search** is the model looking things up while it answers: a librarian
checking today's shelves. But what it searches for, and which names it has
in mind, come from training. Each route has its own crawlers.

## Part B — Meet the crawlers (10 min)

A crawler is a robot that visits websites and copies what it reads. Its
**token** is the name robots.txt uses for it.

| Token | Company | Job | Route | Official doc |
|-------|---------|-----|-------|--------------|
| `GPTBot` | OpenAI | Collects pages that may train OpenAI's models | Training | [OpenAI](https://developers.openai.com/api/docs/bots) |
| `OAI-SearchBot` | OpenAI | Finds pages for ChatGPT search | Search | [OpenAI](https://developers.openai.com/api/docs/bots) |
| `ChatGPT-User` | OpenAI | Opens a page when a user's question needs it | Search (on request) | [OpenAI](https://developers.openai.com/api/docs/bots) |
| `ClaudeBot` | Anthropic | Collects pages that may train Anthropic's models | Training | [Anthropic](https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler) |
| `Claude-SearchBot` | Anthropic | Indexes pages for Claude's search | Search | [Anthropic](https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler) |
| `Claude-User` | Anthropic | Opens a page when a user's question needs it | Search (on request) | [Anthropic](https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler) |
| `Google-Extended` | Google | Not a crawler: a yes/no for training Google's models and grounding its AI products outside Search | Training | [Google](https://developers.google.com/crawling/docs/google-extended) |
| `Googlebot` | Google | Google Search, including AI Overviews and AI Mode | Search | [Google](https://developers.google.com/search/docs/fundamentals/gen-ai-controls) |
| `PerplexityBot` | Perplexity | Finds pages for Perplexity's answers | Search | [Perplexity](https://docs.perplexity.ai/docs/resources/perplexity-crawlers) |
| `Bingbot` | Microsoft | Bing search, the index behind Copilot | Search | [Bing](https://www.bing.com/webmasters/help/which-crawlers-does-bing-use-8c184ec0) |
| `CCBot` | Common Crawl | Builds the free public web archive that many training sets start from | Training | [Common Crawl](https://commoncrawl.org/ccbot) |
| `Applebot-Extended` | Apple | Not a crawler: a yes/no for training Apple's models | Training | [Apple](https://support.apple.com/en-us/119829) |

**OpenAI documents** that blocking `OAI-SearchBot` keeps you out of ChatGPT
search answers, and that for `ChatGPT-User` "robots.txt rules may not apply".
**Google** says `Google-Extended` doesn't affect Search, AI Overviews or AI
Mode, but does cover grounding in its AI products outside Search (it doesn't
list which; the Gemini app may be one). **Apple** says blocking
`Applebot-Extended` doesn't remove you from its search; **Perplexity** says
`PerplexityBot` isn't used for training. In short: training and search are
separate doors.

## Part C — Read your robots.txt and decide (10 min)

Open `https://yoursite.com/robots.txt` in your browser. You might see:

1. **"Not found".** No file, no rules: every crawler may read everything.
2. **`User-agent: *` then `Disallow: /`.** Star = everyone, slash =
   everything. Sam's case: the whole site is closed.
3. **A group naming a token above**, with `Disallow: /`. That crawler is out.

Now decide, on purpose, and write it in your notes:

- **Search crawlers** (every "Search" row above): want to be named in AI
  answers? Let them in. This course assumes you do.
- **Training crawlers** (every "Training" row): your call. Allowing lets
  future models learn from your pages. Blocking is legitimate; that
  company's future models just won't learn from your site.

Let your AI assistant do the typing (prompts below). On a website builder,
robots.txt and any "block AI crawlers" switch live in its settings.

## Part D — Check the bouncer at the door (5 min)

A CDN (often Cloudflare) sits in front of your site like a bouncer. It can
turn crawlers away before they read robots.txt. On Cloudflare, check
([Cloudflare docs](https://developers.cloudflare.com/bots/additional-configurations/block-ai-bots/)):

1. **Security → Settings**, filter by *Bot traffic*, then **AI Crawler and
   Agent access policies** (earlier called "Block AI bots"). Search, Agent
   and Training each have their own setting: check Search says **Allow**.
2. **AI Crawl Control → Crawlers**: an Allow or Block per crawler, with how
   often each visits ([docs](https://developers.cloudflare.com/ai-crawl-control/features/manage-ai-crawlers/)).

Defaults have changed over time: check, don't assume. Cloudflare can also
write Disallow lines into your robots.txt ("managed robots.txt"), so it may
hold rules you never wrote ([docs](https://developers.cloudflare.com/bots/additional-configurations/managed-robots-txt/)).

## Part E — Are you in Common Crawl? (10 min)

Common Crawl is a non-profit that copies a sample of the web about monthly
and gives it away: a public library training sets are built from. GPT-3's
paper says 60% of its training mix was filtered Common Crawl
([paper](https://arxiv.org/abs/2005.14165)). That today's models still lean
on it is **widely believed, not documented**.

1. Open [index.commoncrawl.org](https://index.commoncrawl.org/).
2. Under **Crawl archive**, pick the newest one (top of the list).
3. Under **URL pattern**, type `*.yoursite.com` and press **Search**. It's
   often slow. Lines with your page addresses = you're in that crawl.

Not in? Each crawl is a sample; small sites get missed. It finds pages by
following links and by reading the sitemap in robots.txt. So allow `CCBot`
(robots.txt **and** CDN), list your sitemap ([Challenge 4](../04-readable-site/)),
put your web address in your app-store listing, get listed in directories
([Challenge 5](../05-pages-ais-cite/)), and check again after the next crawl.

## Part F — Wikipedia, Wikidata, and what doesn't help (5 min)

Wikipedia is in published training sets (GPT-3, LLaMA), so it's tempting.
Don't write your own page. A company needs "significant coverage in multiple
reliable secondary sources that are independent of the subject"
([notability](https://en.wikipedia.org/wiki/Wikipedia:Notability_(organizations_and_companies))).
With a conflict of interest you suggest changes on the talk page instead
([guideline](https://en.wikipedia.org/wiki/Wikipedia:Conflict_of_interest)),
and paid editing must be disclosed. Wikidata, the database behind its facts,
discourages items about your own company as self-promotion
([essay](https://www.wikidata.org/wiki/Wikidata:Self-promotion)). Earn press
and reviews; a page follows from those, or it doesn't.

Also no help, or worse (Golden Rule 4: **never fake it**):

- **llms.txt as a shortcut.** No AI company says it trains on it; Google says
  Search ignores it ([guide](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide)).
- **Mass-produced or keyword-stuffed pages, bought links.** Spam under
  [Google's policies](https://developers.google.com/search/docs/essentials/spam-policies).
- **Fake reviews.** Illegal in the US under the FTC's rule, in force since
  October 21, 2024 ([FTC](https://www.ftc.gov/news-events/news/press-releases/2024/08/federal-trade-commission-announces-final-rule-banning-fake-reviews-testimonials)).

**Nobody outside the companies knows** which pages any current model trained
on, how much one site counts, or when the next model is trained.

---

## 🤖 Prompts worth stealing

```
Read my robots.txt [paste it, or tell me the file]. Explain each rule
in plain English. Then list which of these may read my site: OAI-SearchBot,
ChatGPT-User, Claude-SearchBot, Claude-User, PerplexityBot, Bingbot,
Googlebot, GPTBot, ClaudeBot, Google-Extended, Applebot-Extended, CCBot.
```

```
Change my robots.txt so these may read the whole site: [your list].
Keep any Disallow lines for private paths (like /admin). Add a
Sitemap: line if I have a sitemap. Show me the before and after, and
explain every change, before you save anything.
```

```
My site is on [Cloudflare / Wix / Squarespace / Shopify / other]. Guide me
click by click to its AI crawler or bot settings, and explain each option.
```

## ✅ You passed when…

- [ ] You've read your live robots.txt and can explain every line
- [ ] You've written down, per crawler, allow or block, and why
- [ ] Your search crawlers can get in: robots.txt **and** CDN settings checked
- [ ] You know whether your site is in the newest Common Crawl, and the date
- [ ] You can say why you won't write your own Wikipedia page

## 📚 Jargon translator

| Term | Plain English |
|------|---------------|
| Crawler / bot | A robot that visits websites and copies what it reads |
| robots.txt | The sign on your door telling each crawler where it may go |
| Token / user agent | The name a crawler answers to in robots.txt |
| Training crawler | Collects pages for future models: next edition of the encyclopedia |
| Search crawler | Fetches pages for answers now: the librarian checking today's shelves |
| CDN | A service in front of your site (like Cloudflare); the bouncer at the door |
| Common Crawl | A free public copy of the web, made about monthly; a source for training sets |
| Notability | Wikipedia's rule: independent sources must have written about you first |

## 🆘 When it goes wrong

- **robots.txt allows everything, but your CDN shows blocks.** The bouncer
  wins: fix the CDN setting.
- **Your robots.txt changes keep disappearing.** Something else writes the
  file (Cloudflare's managed robots.txt, or your builder). Change it there.
- **You only have an App Store page.** Skip Parts C–D; make sure your
  listing links to a page you control ([Challenge 4](../04-readable-site/)).
- **You blocked a crawler by mistake weeks ago.** Unblock it now. Crawlers
  come back on their own, though it can take weeks. For Google and Bing,
  Search Console and Bing Webmaster Tools help ([Challenge 4](../04-readable-site/)).

➡️ **Next:** [Challenge 4 — A Site Google and the AIs Can Read](../04-readable-site/)

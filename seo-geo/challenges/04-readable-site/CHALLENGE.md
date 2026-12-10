# Challenge 4 — A Site Google and the AIs Can Read

**Mission:** Tell Google and Bing your site exists, check they've actually
read it, and make every page say plainly what your thing is and who it's for,
in one name and one sentence you use everywhere.

**Time:** ~60 minutes

---

## 😱 The story

Ines makes Purlwise, a little app that counts rows for knitters. Her
homepage was lovely: a photo of yarn and the headline "Your craft, your
rhythm". In Challenge 2, five AIs answered "what's a good row counter app for
knitting?" with three bigger apps. None named Purlwise.

When she searched Google for her own app's name, the homepage wasn't there.
Nobody had ever told Google the site existed. And "Your craft, your rhythm"
doesn't say *row counter*, *knitting* or *app*. Her App Store page said "a
knitting companion", her Instagram bio said "yarn tools", a directory said "a
crochet tracker". Four descriptions, one small app. No wonder nothing knew
what it was. This challenge is the plumbing everything after it leans on.

## 🧰 What you'll learn

- How to introduce your site to Google (**Search Console**) and Bing
  (**Bing Webmaster Tools**), and why Bing matters for ChatGPT and Copilot
- What a **sitemap** is, and how to check a page is **indexed**
- Golden Rule 2 in practice: **one name, one sentence, everywhere**
- Page titles, descriptions and an FAQ that answer what buyers ask
- **Structured data** that says who you are, tested with Google's own tool
- What **llms.txt** is, and why it's filed under "unproven" (so you can skip it)

## 📋 Before you start

- [ ] Your Challenge 2 baseline spreadsheet (the questions, and who got named)
- [ ] Your website, and access to wherever it's built (a site builder, or a project your AI assistant can edit)
- [ ] A Google account and a Microsoft account (both free)
- [ ] Links to your profiles: App Store or Google Play page, Instagram, TikTok, LinkedIn, YouTube
- [ ] Challenge 3 done, so you know the crawlers aren't blocked

---

## Part A — Introduce yourself to Google (15 min)

**Google Search Console** is a free dashboard where Google tells you what it
knows about your site. Think of it as a front desk: you prove the site is
yours and hand over a map.

1. Add your site at [search.google.com/search-console](https://search.google.com/search-console).
   A **Domain** property covers every version of your site but needs a line
   added where your web address is registered. A **URL prefix** property can
   be verified with a small tag on your homepage. Ask your AI assistant which
   is easier for your setup and let it walk you through it.
2. **Submit your sitemap.** A sitemap is a table of contents listing every
   page you want found. Most site builders make one at
   `yoursite.com/sitemap.xml`; open it in your browser to check. In Search
   Console go to **Sitemaps**, paste the address, press Submit.
3. **Check your homepage is indexed** ("read and shelved by Google, so it
   *can* show up"). Paste the address into the bar at the top of Search
   Console (that's **URL Inspection**). If it's not on Google, press
   **Request indexing**. Repeat for your two or three most important pages.

Google can take days or weeks with a new site: normal (Golden Rule 6).

## Part B — Introduce yourself to Bing too (10 min)

Bing matters for AI answers more than its share of web searches suggests.
**Copilot:** Microsoft documents that Copilot searches the web with Bing.
**ChatGPT:** OpenAI's help pages say ChatGPT search "sometimes partners with
other search providers" and link Microsoft's privacy statement for them.
It's widely reported that this means Bing. How much ChatGPT leans on Bing
next to its own crawler, nobody outside OpenAI knows.

1. Sign in at [bing.com/webmasters](https://www.bing.com/webmasters) and
   choose **Import from Google Search Console**. It copies your verified site
   and its sitemap, so you don't verify twice.
2. Run Bing's **URL Inspection** on your homepage, as in Part A.
3. Search `site:yoursite.com` on bing.com. Few or no pages is normal so far.

> 💡 Bing's AI Performance report (in preview when this was written) shows
> which of your pages Copilot cites. Empty for now; look again in Challenge 8.

## Part C — One name, one sentence (10 min)

Write one sentence that says **what it is, who it's for, and how it
differs**. Ines's:

> Purlwise is a row counter app for knitters that keeps a separate count
> for every project, even offline.

Not clever. *Findable.* Borrow the words from your Challenge 2 questions.
Add a tab called **One story** to your spreadsheet. List every place your
product is described (homepage, About page, App Store and Google Play,
social bios, directories) and paste what each says today. Mark each one that
doesn't use your exact name and sentence, and fix them this week.

How sure is this? Google documents that it uses structured data (Part E) to
tell organizations apart. That one consistent description helps an AI
*remember* you correctly is widely believed, not proven: no AI company has
published evidence about specific brands.

## Part D — Titles, descriptions and an FAQ (10 min)

Every page has a **title** (the blue link in search results) and usually a
**meta description** (the grey text under it): the label on the jar. "Home"
and "Welcome!" are empty jars. Have your AI rewrite them (prompts below) to
say what the page offers and who it's for. Google documents that it sometimes
rewrites titles and snippets, so a clear label is a strong hint, not a
guarantee.

Then an **FAQ page**: the buyer questions from your baseline plus a few real
customers ask ("Is it free?", "Does it work for crochet?"). Answer each in
one or two plain sentences first, as normal text, not inside images. Google's
guide to its AI features asks for useful content people want; Microsoft's
guidance for Copilot asks for direct answers and clear structure in the page
text. You don't need special FAQ markup: Google stopped showing FAQ rich
results in 2026.

## Part E — Structured data, tested (10 min)

**Structured data** (written in a format called **JSON-LD**) is a hidden
label for machines, like the barcode on a book: the cover is for people, the
barcode is for the till. Add **Organization** data to your homepage: name,
website, logo, your one sentence, and **sameAs**, a list of your official
profiles (App Store, Google Play, LinkedIn, Instagram, YouTube). Google
documents that it uses this to understand and tell apart organizations.

Apps can use **SoftwareApplication** instead, but Google documents that it
needs ratings or reviews to show it. No real ratings on your page? Stick to
Organization, and never invent ratings. Then test: open Google's [Rich Results Test](https://search.google.com/test/rich-results),
paste your homepage address, run it. You want your item detected with **no
errors** (warnings about optional fields are fine). Be honest about what this
does: it helps search engines. No AI company says it uses this markup for
training.

## Part F — llms.txt, honestly (5 min)

**llms.txt** is a plain-text summary of your site for AI tools, at
`yoursite.com/llms.txt`. It's a 2024 proposal, not a standard. Google says
Google Search ignores it, so it neither helps nor harms there; in 2025 a
Google search advocate said no AI system used it. No AI company says it reads
it for training. Our advice: **skip it** unless your hosting logs show AI
tools asking for `/llms.txt`. If you add one, keep it to your one sentence
and links to your main pages, and don't expect a measurable change.

---

## 🤖 Prompts worth stealing

```
Check my site for a sitemap: open /sitemap.xml and robots.txt and tell me
whether a sitemap exists, lists all my main pages, and is named in
robots.txt. Explain any fix in plain English before changing anything.
```

```
My one-sentence description: [paste it]. For each main page, show me the
current title and meta description, then suggest new ones that say plainly
what the page offers and who it's for, short enough not to be cut off in
search results. Don't change anything until I pick.
```

```
Build an FAQ page from these questions: [paste them]. Answer each in one
or two plain sentences first, then detail. Use only facts I give you and
ask me when you don't know. Normal text, no images, no FAQ markup.
```

```
Add Organization structured data (JSON-LD) to my homepage only. Name:
[name]. URL: [site]. Logo: [logo address]. Description: [my one sentence,
exactly]. sameAs: [profile links]. It must match what the page visibly
says. Then tell me how to check it in Google's Rich Results Test.
```

## ✅ You passed when…

- [ ] Your site is verified in Google Search Console and Bing Webmaster Tools, with the sitemap submitted in both
- [ ] URL Inspection shows your homepage is indexed, or you've requested it
- [ ] Your one sentence is written, and your **One story** tab lists every place it belongs
- [ ] Your main pages have titles and descriptions that say what and who
- [ ] An FAQ page answers your baseline questions in plain text
- [ ] The Rich Results Test finds your Organization data with no errors

## 📚 Jargon translator

| Term | Plain English |
|------|---------------|
| Search Console | Google's free front desk for site owners: what it has read, and what went wrong |
| Bing Webmaster Tools | Microsoft's front desk. Bing feeds Copilot, and reportedly ChatGPT search |
| Sitemap | A table of contents listing every page you want found |
| Indexed / URL Inspection | Read and shelved by a search engine / asking it "have you read this page?" |
| Title / meta description | The label on the jar: the blue link and grey text in search results |
| Structured data / JSON-LD | A barcode on your page: invisible to people, read by machines |
| sameAs | The part of the barcode saying "these profiles elsewhere are also us" |
| llms.txt | A proposed summary file for AI tools. Unproven; Google Search ignores it |

## 🆘 When it goes wrong

- **Verification fails.** Changes where your address is registered can take
  hours to spread. Wait, or switch to a URL prefix property and the homepage
  tag. Ask: *"Search Console can't verify my site. Check whether the tag is
  on the live homepage, then explain the next step."*
- **"Couldn't fetch" on your sitemap.** Open its address in your browser. An
  error page means it doesn't exist yet: ask your AI to create one, or find
  the sitemap setting in your site builder.
- **"Discovered, currently not indexed."** Google knows the page but hasn't
  read it yet, common for new sites. Request indexing once and wait two to
  four weeks; pressing the button daily doesn't help.
- **Rich Results Test says "No items detected".** The markup isn't live yet
  or is on another page. Ask your AI where it put it.
- **Your site builder won't let you edit code.** Most have a "custom code"
  or "header code" setting. Ask: *"My site is on [builder]. Where do I paste
  structured data and change page titles?"*

➡️ **Next:** [Challenge 5 — Get Onto the Pages the AIs Cite](../05-pages-ais-cite/)

---
layout: post
title: "How to screen submissions for AI-generated text"
categories: [tools, tutorial, ai]
tags: [ai-detection-api, ai-detector, ai-generated-text, guest-posts, editorial-workflow, false-positive-rate, content-moderation]
description: "Learn how to screen submissions for AI-generated text with an AI detection API: compare tools, set score thresholds, and build a fair review workflow."
---

**An** AI detection API is a REST endpoint: you send it text with an API key, and it returns a probability score from 0 to 1 that the text was written by ChatGPT, Claude, Gemini, or another large language model. Many also return sentence-level scores, so you can see which passages drove the verdict.

For marketers who accept guest posts, freelance drafts, or user-generated content, an AI detection API is only one step in a screening workflow. That workflow also needs score thresholds, human review, and an appeal path for contributors who get flagged. A single number from one vendor should start a conversation, not end one.

Most top-ranking guides list tools and mention "tests," but they publish no false positive rates, no threshold advice, and no workflow. Editors are left guessing what a score of 0.62 means for a real submission from a real writer.

This step-by-step guide fills those gaps. It compares 12+ AI detectors with pricing normalized per million words and checks accuracy claims against the RAID benchmark and independent studies. It also walks through a submission pipeline with code, accept, review, and reject threshold bands, and a DIY method for testing any detector on your own past content.

**Quick answers**

- Treat a detector score as evidence, not a verdict. A 0.62 means "look closer."
- Start with three bands: below 0.3 passes, 0.3 to 0.8 goes to a human, above 0.8 gets a multi-signal review. Adjust them with your own data.
- Skip scoring for drafts under about 300 words, and take extra care with ESL writers.
- Before you pick a vendor, test two or three on 100+ of your own past submissions.

## What Is an AI Detection API and How Does It Work?

An AI detection API is a web service that scores text for signs of machine authorship. Your code sends an HTTP POST request to a REST endpoint, includes an API key in the request header, and receives a JSON response. No dashboard or copy-pasting is needed, so screening can run inside your CMS or submission form.

It works by running a classifier trained on large sets of human-written and AI-generated text. Older detectors, such as the GLTR research tool, measured per-token perplexity and burstiness. Perplexity is how predictable each word is to a language model, and burstiness is how much that predictability varies from sentence to sentence.

Modern AI detection vendors mostly use fine-tuned transformer classifiers instead. These models learn subtler patterns from text produced by ChatGPT, Claude, Gemini, and other large language models. They usually hold up better than perplexity scoring on newer models and longer documents.

Most detectors return a document-level probability score from 0 to 1. Many also return sentence-level or per-section labels. For example, the Copyleaks AI Text Detection API returns a human-or-AI classification for each section of text, according to Copyleaks.

Some add per-token heatmaps or explainability features. These include AI Logic-style written reasons and highlighted spans that show an editor which passages pushed the score up. A response might look like this (illustrative only, not any one vendor's schema):

```json
{
  "score": 0.62,
  "label": "mixed",
  "sentences": [
    { "text": "Content marketing starts with the reader.", "probability": 0.18 },
    { "text": "In conclusion, consistency is key to success.", "probability": 0.91 }
  ]
}
```

A score estimates how likely text is to be AI-written. It does not prove who wrote it. Detectors struggle most with mixed authorship, where a writer drafts by hand and then uses AI to edit, or where AI drafts and a human rewrites. That gap is the difference between AI-assisted and AI-generated text.

Many services accept more than raw text. Common options include file uploads (PDF, DOCX), URLs to scan, batch or bulk endpoints for many documents at once, and webhooks that post results back when an asynchronous scan finishes. Bulk endpoints and webhooks matter most for teams screening dozens of submissions a week.

An AI detection score is evidence, not a verdict. A 0.62 tells an editor to look closer, not to reject a writer. Turning that number into a fair decision takes thresholds, human review, and an appeal path.

## What Should Marketers Look for in an AI Detection API?

The best detector for a marketing team names the models it detects, publishes a sourced false positive rate, and explains what happens to your text. These eight criteria come from vendor documentation and published benchmarks, not from first-hand testing.

- **Accuracy on modern models.** Check whether the vendor names current models such as GPT-5, Claude 4.5, and Gemini 2.5 or later. A supported-models list that stops at GPT-3 or GPT-4 is a red flag.
- **A published false positive rate, with its source.** Pangram, an AI detection vendor, lists a "1 in 10,000" false positive rate on its API page, which is a vendor claim. Ask whether each figure comes from the vendor, the RAID benchmark, or a peer-reviewed study. Give independent sources more weight.
- **Resistance to paraphrased or humanized text.** Results vary widely by study. The AI Rankings reports paraphrased-text accuracy of 92.5% for Pangram, 22.5% for Copyleaks, and 2.5% for GPTZero (IJEI 2026), plus 96.7% for Originality.ai on RAID 2024.
- **Granularity and explainability.** A single document-level score tells an editor little. The Copyleaks AI Text Detection API returns a human-or-AI classification for each section of text, according to Copyleaks documentation. Sentence-level scores and heatmaps show which passages drove the verdict.
- **Pricing model.** Vendors charge pay-per-word, per-character, or through credits. Sapling bills per 1,000 characters while Pangram bills per million words, per Sapling and Fritz AI. Always normalize every quote to cost per 1M words before comparing.
- **Language coverage and minimum text length.** Copyleaks covers 30 languages and Pangram lists 24. Ask each vendor for its minimum word count, since short texts produce less reliable scores.
- **Developer experience.** Look for clear docs, SDKs, batch processing, webhooks, published latency, and an SLA. Most comparison guides list rate limits as a criterion but never report actual numbers. Ask the vendor for rate limits in writing before you sign.
- **Privacy for unpublished manuscripts.** Confirm how long submitted text is retained and whether it is used to train models. Ask for SOC 2 documentation and whether an on-prem or private deployment option exists.

## Which AI Detection APIs Are Worth Considering in 2026?

The tools worth shortlisting in 2026 are the ones with documented endpoints, clear pricing, and published accuracy data you can check. The 14 tools below are a starting point for a marketer's test, not a final ranking.

### 1. Pangram

Pangram is an AI detection API built for publishers and platforms that need a very low false positive rate at volume. Pangram offers multilingual detection and separate model tiers, so teams can choose a faster model or a stronger one.

**Best for:** Editors screening high volumes of guest posts.

**Limitation:** The newest Pangram model tier costs much more per word than the older one.

**Pricing:** Paid plans

### 2. Originality.ai

Originality.ai is an AI detector with an API, aimed at content marketers and SEO agencies that buy freelance writing. Originality.ai pairs AI detection with plagiarism checks, and it posts strong results on paraphrased text in the RAID benchmark.

**Best for:** Agencies that want AI and plagiarism screening in one call.

**Limitation:** API access sits on the Enterprise plan, not the entry-level plans.

**Pricing:** Paid plans

### 3. GPTZero

GPTZero is a widely known detector with an API, suited to small teams that want to try an API before committing. GPTZero returns sentence-level highlights, and its free tier lets a marketer test a modest monthly volume of words.

**Best for:** Small content teams running a low-cost pilot.

**Limitation:** Independent tests on humanized text report results that vary widely by source.

**Pricing:** Free plan available

### 4. Copyleaks

Copyleaks is an AI detector for organizations that publish or review content in many languages. The Copyleaks AI Text Detection API classifies each section of a document as human or AI, and it supports multilingual detection beyond English.

**Best for:** Global brands that receive non-English submissions.

**Limitation:** One 2026 study found weaker results on paraphrased or humanized text.

**Pricing:** Paid plans start at about $7.99 per user per month on third-party listings, with API access billed by usage. Confirm current rates with Copyleaks.

### 5. Sapling

Sapling is an AI detector for developers who want transparent, pay-per-character pricing and quick setup. Sapling returns sentence-level and per-token scores in its JSON response, and it offers a free developer key with a daily character allowance.

**Best for:** Developers building a lightweight submission check.

**Limitation:** Character-based billing makes cost estimates harder for teams that budget in words.

**Pricing:** Free plan available

### 6. Winston AI

Winston AI is an AI content detector with an API that suits publishers and agencies who want a simple credit-based plan for checking freelance drafts. Winston AI charges one credit per word, which makes budgeting easy for teams that know their monthly volume. Winston AI also returns a sentence-level prediction map, so an editor can see which passages pushed the score up.

**Best for:** Agencies screening a steady flow of blog drafts.

**Limitation:** The roughly 95% accuracy figure comes from the vendor, so test Winston AI on your own past submissions first.

**Pricing:** Paid plans

### 7. Phrasly (AI Detector and AI detection API)

Phrasly, an AI writing and detection platform, offers a free AI detector that suits marketers who want a quick, no-code way to check a single draft. Editors can paste text into the Phrasly AI Detector without writing code, and after the first few checks, Phrasly asks for a free account, with no credit card required. Teams that want to screen submissions for AI-generated text inside a CMS or submission pipeline can review [Phrasly's AI detection API](https://business.phrasly.ai/ai-detection-api) details.

**Best for:** Spot checks on individual guest posts, with an API option for pipeline screening.

**Limitation:** The free tool checks one draft at a time in the browser. The API handles batch use, with a 50-word minimum per request, per its docs. Phrasly also sells an AI humanizer, so treat its accuracy claims as vendor-reported and test it on your own samples first.

**Pricing:** Free plan available. API pricing starts at $0.02 per 1,000 words on Phrasly's API page.

### 8. Turnitin

Turnitin is an academic integrity platform whose AI writing detection suits universities and education publishers more than marketing teams. Turnitin reports a document-level false positive rate under 1% for documents with 20% or more AI writing, a narrower claim than it first appears. Turnitin also combines AI detection with its long-standing plagiarism database in one report.

**Best for:** Education publishers that already hold a Turnitin license.

**Limitation:** Turnitin's Core API is open only to licensed institutions and approved integration partners. There is no self-serve key.

**Pricing:** Not publicly listed. Sold through institutional licenses.

### 9. ZeroGPT

ZeroGPT is a widely used AI text checker with a business API that suits small teams wanting a familiar name for basic screening. ZeroGPT highlights the sentences it scores as likely AI-generated, which helps editors explain a flag to a contributor. ZeroGPT also offers batch file uploads for longer documents. Its pay-as-you-go business API covers AI detection plus plagiarism checking, paraphrasing, summarizing, and grammar tools.

**Best for:** Low-stakes first-pass checks on user-generated content.

**Limitation:** ZeroGPT publishes little independent benchmark data for its API, so run your own false positive test before trusting its scores. One 2026 review put real-world accuracy at 67% to 85%, against the vendor's 98% claim.

**Pricing:** Free plan available

### 10. Hive

Hive is a content moderation platform whose detection API suits brands that need to screen images, video, and text in one place. Comparisons cite accuracy above 99% for Hive's AI media detection, mostly on images and video. Hive is built for high-volume API use, which fits platforms handling large amounts of user uploads.

**Best for:** Community platforms moderating mixed media at scale.

**Limitation:** Hive's strongest published results focus on AI media, so test text detection separately on your own drafts.

**Pricing:** Paid plans

### 11. AI or Not

AI or Not is a multi-format detection API that suits marketing teams screening images and video alongside written submissions. One integration can check text, images, video, and deepfakes, which helps brands that accept mixed-media user-generated content. Each check returns a verdict with a confidence level, so editors can route borderline items to human review.

**Best for:** Teams moderating visual and written content together.

**Limitation:** Text detection is one product among several, and its accuracy figures come from the vendor. Test AI or Not on your own past submissions before trusting them.

**Pricing:** Free tier. The API is listed at $5 per million words, and a Business plan costs $100 a month, per AI or Not's site.

### 12. Walter Writes

Walter Writes is an AI writing platform that pairs a humanizer with an AI detector, and it suits small teams that want a low-cost second opinion. Walter Writes appears in third-party comparison tables with RAID benchmark results, which few budget tools publish. Its detector returns a probability score, so you can compare it directly against your primary AI detection API.

**Best for:** A cheap second-detector check on borderline scores.

**Limitation:** Walter Writes is built mainly around humanizing text, so confirm its API terms, rate limits, and data retention before sending unpublished drafts.

**Pricing:** Paid plans

### 13. Grammarly

Grammarly, the writing assistant used across many marketing teams, (now part of Superhuman) offers an AI detector inside its apps and lists an AI Detection API in beta for organizations. It suits editors who already work in Grammarly daily. Grammarly Authorship records how a document was written, including typed, pasted, and AI-assisted text, which gives editors process evidence instead of only a probability score.

**Best for:** Teams that want writing-history evidence for mixed authorship.

**Limitation:** Grammarly's AI Detection API is in beta and aimed at organizations, so confirm access, pricing, and limits before you build a pipeline on it.

**Pricing:** Free plan available

### 14. Open-source models and unified APIs (Hugging Face, Eden AI)

Open-source detector models on Hugging Face and unified APIs such as Eden AI suit developers who want flexibility over a single vendor. Hugging Face hosts detector models you can call through Inference Providers or run on your own servers, which keeps unpublished drafts in-house. Eden AI routes one request to several commercial detectors, so you can compare scores side by side.

**Best for:** Developers building multi-detector or self-hosted pipelines.

**Limitation:** Many free Hugging Face detectors date from the GPT-2 era and perform poorly on ChatGPT, Claude, and Gemini text, while Eden AI adds a middle layer to your costs and data flow.

**Pricing:** Free plan available

## How Much Does an AI Detection API Cost per Word?

Pricing for metered plans differs by roughly twentyfold per million words between the cheapest and most expensive published rates. Other vendors sell flat monthly subscriptions or quote enterprise deals privately. The table converts every published rate to a relative cost per 1 million words where the public numbers allow it. AI or Not and Phrasly publish direct per-word rates, so the table shows those in dollars per million words instead of a multiple. Check what each rate covers before you compare.

Vendors bill in different units. Sapling charges per character, Winston AI charges per credit, and Pangram charges per word, so the raw rates cannot be compared until they are converted.

Here is one conversion. Sapling lists a flat rate per 1,000 characters. At about 5 characters per word, 1 million words is roughly 5 million characters, which is 5,000 billable blocks of 1,000 characters, so the cost per million words is 5,000 times the listed block rate. Winston AI works the same way. One credit covers one word and credits are sold in 500,000-credit packs, so 1 million words takes two packs, per Eden AI.

| API | Pricing model | Relative cost per 1M words (Sapling = 1x) | Free tier | Languages | Output granularity | Source and date checked |
|---|---|---|---|---|---|---|
| Sapling | Per character (flat rate per 1k chars) | 1x (lowest listed metered rate) | Developer key, 50,000 chars/day | Not published | Sentence and per-token scores | Sapling, 2026 |
| Pangram 3 | Per word | 2x | Not published | 24 | Not published | Fritz ai and Pangram, 2026 |
| Pangram 4 | Per word | 20x | Not published | 24 | Not published | Fritz ai and Pangram, 2026 |
| Winston AI | Credits (1 credit per word, sold in 500k packs) | ~2.8x | Not published | Not published | Sentence-level prediction map | Eden AI, 2026 |
| AI or Not | Per word (API), plus plans | Not compared; lists $5 per 1M words | Free tier | Not published | Verdict with confidence level | AI or Not, 2026 |
| Phrasly | Per word (API), plus free web tool | Not compared; lists from $20 per 1M words | Free web checks | Not published | Overall and sentence-level | Phrasly, 2026 |
| Originality.ai | Subscription (API on Enterprise plan) | Cannot normalize from public data | Not published | Not published | Not published | Sapling, 2026 |
| GPTZero | Subscription (Premium and Pro tiers) | Cannot normalize from public data | 10,000 words/month | Not published | Sentence-level highlights | TextSight, 2026 |
| Walter Writes | Subscription (monthly plan) | Cannot normalize from public data | Not published | Not published | Probability score | Eden AI, 2026 |
| Copyleaks | Subscription from about $7.99/user/month, API by usage | Cannot normalize from public data | Not published | 30+ | Human or AI label per section | Copyleaks, 2026 |
| Turnitin | Institutional license | Cannot normalize from public data | Not published | Not published | Not published | Not publicly listed |

List price is only part of the bill. The cheapest option can cost more overall if its false positives send extra drafts to editors for manual review. The section on setting accept, review, and reject thresholds shows how to account for that labor.

## How Accurate Are AI Detectors, and What Is Their False Positive Rate?

AI detectors range from highly accurate to nearly useless depending on the text, the model, and who ran the test. For marketers judging real contributors, the false positive rate matters more than any headline accuracy figure.

Two terms explain most of the numbers. AUC (area under the curve) measures how well a detector separates human and AI text across every possible threshold, where 1.0 is perfect and 0.5 is a coin flip. The false positive rate is the share of genuinely human writing that the detector wrongly labels as AI.

Headline accuracy can hide the cost that matters most to an editor. A detector that is 95% accurate overall might still flag 1 in 20 honest writers. Each false positive is a freelancer accused of something they did not do, and that damages trust faster than a missed AI draft.

The RAID benchmark is the closest thing the field has to a shared test set. RAID covers text from many models, domains, and adversarial attacks, including paraphrasing. Even so, most accuracy numbers published online come from vendors testing their own products or from affiliate sites that earn commissions on signups.

Results on paraphrased or humanized text show how far the numbers can spread. The AI Rankings compiles these figures: Pangram 92.5% (IJEI 2026), Originality.ai 96.7% (RAID 2024), GPTZero 2.5% (IJEI 2026), Copyleaks 22.5% (IJEI 2026), and Turnitin 50.0% (IJEI 2026). The Originality.ai score comes from a different benchmark and a different year than the rest, so the five figures are not a true head-to-head comparison.

Vendor false positive claims also come with conditions. Pangram lists a "1 in 10,000" false positive rate on its API page, which is a vendor-reported figure on the vendor's own test data. Turnitin reports a document-level false positive rate under 1% only for documents with 20% or more AI writing, so the claim does not describe short texts or drafts with a small amount of AI help.

Benchmarks disagree, and none of them use your contributors, your topics, or your word counts. The most reliable way to judge any detector is to run it on a sample of your own past submissions before you trust its scores.

## Can AI Detectors Catch Humanized Text or Wrongly Flag ESL Writers?

A detector can catch some paraphrased or humanized AI text, but humanizer and paraphrase tools lower scores, and results vary widely by vendor. On paraphrased or humanized text, The AI Rankings reports accuracy of 96.7% for Originality.ai (RAID 2024) and 92.5% for Pangram (IJEI 2026). The same source reports 50.0% for Turnitin, 22.5% for Copyleaks, and 2.5% for GPTZero (IJEI 2026).

Those figures come from different studies with different test sets. Treat them as a reason to run your own test, not as a final ranking.

Detectors can also wrongly flag non-native English (ESL) writers. Detectors reward surprise and penalize predictability, and ESL writers often use simpler vocabulary and safe, textbook wording. Picture a freelancer in Brazil who writes, "This software is very useful for small businesses because it saves time and money." The sentence is honest and clear, and it is exactly the kind of plain pattern a model can score as likely AI.

ESL bias is not the only false positive risk. Short texts give the model too little signal, and formulaic content such as listicles, product specs, and legal boilerplate reads as predictable by design. Drafts lightly edited with Grammarly or another AI tool also blur the line between AI-assisted and AI-generated writing, so mixed authorship can push a human draft into the review band.

Editors can reduce these errors with a few simple rules. Set a minimum word count and skip scoring below it. Review results by language, never auto-reject on a detector score alone, and add an extra check, such as revision history or a short author conversation, for contributors who identify as ESL.

Multilingual detection claims need the same scrutiny. The Copyleaks AI Text Detection API covers 30 languages, and Pangram lists support for 24 languages on its API page. Support is not the same as accuracy, so ask each vendor for per-language false positive rates and test samples in every language you publish.

## How Do You Add an AI Detector API to Your Editorial Workflow?

You add an AI detection API to an editorial workflow by placing it between intake and human review. The API should never make the final call by itself. The seven steps that follow take a submission from policy to appeal.

### Step 1: Publish an AI-use policy

A written AI-use policy tells contributors what is allowed before any draft gets screened. For example, you might allow AI-assisted outlining, grammar fixes, and research summaries, but ban fully AI-generated drafts submitted as original work. State clearly that every submission passes through an AI detection API and a human editor.

### Step 2: Capture and clean submissions at intake

Collect drafts through a form or your CMS so every file arrives in the same format. Before scoring, strip HTML tags, code blocks, and quoted passages, because a detector should only judge the writer's own prose. Enforce a minimum length, such as 300 words, since short texts give noisy scores.

### Step 3: Call the AI detection API

Most are REST endpoints that take a POST request with an API key in the header and the text in a JSON body. The examples use a placeholder endpoint and field names. They are illustrative only, so check your vendor's docs for the real URL, auth header, and response format.

```bash
curl -X POST https://api.example-detector.com/v1/detect \
  -H "Authorization: Bearer $DETECTOR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"text": "Paste the cleaned draft here."}'
```

```python
import os
import requests

resp = requests.post(
    "https://api.example-detector.com/v1/detect",
    headers={"Authorization": f"Bearer {os.environ['DETECTOR_API_KEY']}"},
    json={"text": cleaned_draft},
    timeout=30,
)
resp.raise_for_status()
data = resp.json()

score = data["ai_probability"]  # 0 to 1
for s in data.get("sentences", []):
    print(round(s["score"], 2), s["text"][:80])
```

If your CMS runs on Node.js, the same request works with JavaScript \`fetch`. Store the overall probability score and the sentence-level scores, because editors need both during review.

### Step 4: Batch requests and handle rate limits

High-volume publishers should use bulk endpoints and webhooks instead of one request per draft. The service then posts results back to your server when scoring finishes. Retry failed calls with exponential backoff (for example, 1, 2, then 4 seconds), and log latency for each request so you notice slowdowns early.

### Step 5: Route each draft by threshold band

Map the probability score to three bands: auto-pass, human review, or escalate. A low score moves the draft to normal editing, and a middle or high score sends it to a person. Set the exact cut-offs from your own test data, not from a vendor's default.

### Step 6: Run a multi-signal review

A flagged draft needs more than one signal before anyone draws a conclusion. Editors can check:

- A second AI detector from a different vendor (Grammarly and GPTZero now share a parent company, Superhuman, so they do not count as independent opinions)
- A plagiarism check
- Google Docs revision history or tracked changes
- Spot-checks of sources, quotes, and citations
- A short author interview about how the piece was written

### Step 7: Share the decision and allow an appeal

Tell the contributor what was flagged and why, using neutral language. Allow resubmission or an appeal with evidence such as drafts or notes. Record every outcome, including overturned flags, so you can recalibrate thresholds over time.

A sample message for a flagged draft:

> Thanks for submitting "[Title]." As part of our standard review, every draft is checked with an AI detection tool, and some passages in yours were marked for a closer look. This is not a finding that you broke our policy. Could you share your revision history or working notes within seven days? If you prefer, you can also revise and resubmit. We are happy to talk it through.

## How Should You Set Score Thresholds for Accept, Review, or Reject?

Set three score bands for your detector and treat them as starting points to calibrate, not industry standards. A practical first draft looks like this: a probability score below 0.3 passes, 0.3 to 0.8 goes to human review, and above 0.8 triggers a multi-signal review. Never auto-reject a submission on the AI detection API score alone, because even a 0.95 is a statistical estimate, not proof.

The multi-signal review for high scores should combine a second detector, a plagiarism check, the draft's revision history, and a short conversation with the contributor. A writer who can share Google Docs version history and explain their sources usually settles the question in minutes.

Sentence-level scores tell you more than the document score. Most return a JSON response with an overall probability plus an array of per-sentence or per-section results, and the Copyleaks AI Text Detection API returns a human-or-AI classification for each section of text. Check what share of sentences are flagged and where they cluster: a flagged intro and conclusion around a human-written middle often points to mixed authorship, not a fully AI-generated post.

Adjust the bands for edge cases. For texts under roughly 300 words, raise the review threshold or skip scoring, since short passages give detectors too little signal. For ESL contributors and for AI-assisted drafts your policy allows, such as grammar cleanup with ChatGPT, Claude, or Gemini, lean on human review rather than tightening the bar.

Price your thresholds with a "cost per false positive" metric: editor review minutes multiplied by hourly rate, plus contributor relationship risk. As a hypothetical illustration, take 1,000 human-written submissions a month and 30 minutes of editor time per flag, so each false flag costs half an hour of paid editor time before any damage to the relationship. A cheap API with a 2% false positive rate creates 20 false flags, or 10 editor hours a month, while a pricier API with a 0.1% rate creates one flag, or half an hour, so the pricier option wins unless its extra monthly cost is more than about 9.5 hours of editor pay.

Revisit your thresholds every quarter and whenever the vendor ships a new model version. A model update can shift score distributions overnight.

## How Can You Test an AI Detector on Your Own Content?

The most reliable way to test a detector is a private benchmark built from your own submissions. Public results such as the RAID benchmark are useful context, but vendor-run and affiliate-run numbers often disagree, and none of them reflect your writers or your topics.

1. **Collect 100 or more verified human samples.** Use posts published before 2022, or pieces with confirmed authorship such as staff articles with version history. Include ESL authors and short pieces under 300 words, because those groups produce most false positives.
2. **Generate matching AI samples on the same briefs.** Give ChatGPT, Claude, and Gemini the same assignments your human writers received. Then add paraphrased and humanized versions, plus mixed drafts where a human rewrote half of an AI draft or AI expanded a human outline.
3. **Run 2 or 3 candidate APIs through their free tiers.** Free developer keys and trial quotas are usually enough for a few hundred samples. Send every sample to every API through the same REST endpoint workflow so the comparison stays fair.
4. **Record five numbers in a simple scoring sheet.** Track false positive rate on human samples, detection rate on AI samples, AUC if you can calculate it from the 0 to 1 probability scores, average latency, and projected monthly cost at your volume. Add separate rows for ESL, short, humanized, and mixed-authorship results.
5. **Pick the API with the lowest false positive rate that still catches the most humanized text.** A detector that flags every AI draft but also flags one in twenty of your real writers will cost more in editor time and lost contributors than it saves.
6. **Repeat the test after every vendor model update.** Keep the test set private so vendors cannot tune for it and your scores stay comparable from quarter to quarter.

## What Happens to Unpublished Drafts You Send to an API?

A detection API receives the full text of every draft you check. That can include embargoed launches, client copy, and unpublished guest posts. Before you send real submissions, get written answers to these questions from each vendor:

- **Retention:** How long does the vendor store submitted text and the returned scores? Can you request deletion, or set retention to zero?
- **Training:** Is submitted text ever used to train or tune the vendor's detection models? Is that the default, and can you opt out?
- **Data residency:** Where is text processed and stored? This matters if contributors or clients sit under GDPR or similar rules.
- **SOC 2:** Does the vendor hold a current SOC 2 Type II report, and will it share the report under NDA?
- **DPA:** Will the vendor sign a data processing agreement (DPA) that covers your use case?
- **Self-hosting:** For embargoed or client content, ask about on-prem or self-hosted deployment. Sapling, for example, offers this option, so text never leaves your servers.
- **Contributor terms:** Update your submission guidelines to say that drafts may be screened by a third-party AI detection service.

## FAQ: AI Detection APIs

### Is there a free AI detection API?

Yes, but free plans come with tight limits. Sapling offers a free developer key of 50,000 characters a day, according to Sapling. GPTZero's free tier gives 10,000 words a month, per TextSight. Open-source detectors such as roberta-base-openai-detector were built in the GPT-2 era and are unreliable on text from ChatGPT, Claude, or Gemini.

### Does GPTZero have an API?

Yes, GPTZero offers an API. Paid access comes through monthly Premium and Pro plans, and current rates are listed per TextSight. Superhuman (formerly Grammarly) announced in June 2026 that it would acquire GPTZero, and it has since said GPTZero is now part of Superhuman. Check current API terms and pricing before you sign a long contract.

### Does Grammarly have an AI detection API?

Yes, in beta. Grammarly lists an AI Detection API (Beta) on its developer site for organizations, and it also offers AI detection inside its own apps. Because the API is in beta, confirm access, pricing, and limits with Grammarly before you build on it.

### Which detectors support languages other than English?

The Copyleaks AI Text Detection API covers 30 languages, according to Copyleaks. The Pangram API lists support for 24 languages on its Pangram page. Language support does not mean equal accuracy, so test each language you actually publish in.

### Which AI detector API is the most accurate?

No single AI detector API wins everywhere, because benchmarks disagree. On paraphrased or humanized text, The AI Rankings cites Pangram at 92.5% (IJEI 2026) and Originality.ai at 96.7% (RAID 2024), while GPTZero scored 2.5% in the IJEI 2026 study. Run your own test on past submissions before you choose.

## Screen Submissions Fairly, Not Just Fast

A fair screening workflow uses an AI detection API as one input, not as the judge. Choose a vendor by its published false positive rate and its cost normalized per million words, not by a headline accuracy claim. Then set calibrated accept, review, and reject bands that fit your own content.

Keep a human editor in the loop for every flagged draft. Give contributors a clear appeal path, and let them share revision history or talk through their process. Test any detector on a sample of your past submissions, including short pieces and work from ESL writers, before you trust its scores.

A detector score of 0.62 is a reason to ask a contributor a question. It is not proof that the contributor broke your rules. Editors who treat the score as the start of a conversation will catch more real problems and lose fewer good writers.

# Project 3 Planning

## Community

**r/GradSchool** — a Reddit community where current and prospective graduate students ask questions, share experiences, and give advice about navigating academic programs.

I chose this community because the discourse is genuinely varied in a way that maps onto a meaningful classification problem. A single post asking "should I email my advisor?" can receive responses ranging from a detailed, experience-backed guide on professional norms, to a one-word "yes," to a hostile "why are you even asking this." The stakes are also real: users are often making high-stress decisions about advisors, funding, dropping out, or switching programs — so the quality of the response they receive actually matters. That combination (high variance in response quality + meaningful real-world consequences) makes this a good fit for classification. A trivial community where all posts are similar would produce a boring, low-signal dataset.

---

## Labels

**Substantive**: The post provides specific, concrete, experience-backed information that addresses the question with enough detail for the reader to act on — not just what to do, but how or why.

- *Example 1*: "First, a few things about stats grad school in the US. Most PhD programs allow you to Master out... Statistics and biostatistics PhD programs aren't that different... The biggest parts of a stats or biostats PhD application are letters of rec and math grades. Research experience isn't prioritized as much since undergrads usually don't do real stats research... competitive applicants usually have mostly A's in math classes. Multivariable calc, linear algebra, and real analysis are pre-reqs for most stats PhDs." — Specific prereqs, specific application criteria, sourced from personal experience and advisor conversations.
- *Example 2*: "Make goals for your day and your readings. So each working hour should serve a specific purpose. You should also take initiative to solve your own problems and confusions. Unlike work, you don't have a boss or older coworker you can just email to get help at anytime. Also everything you do will be self directed and with mild/nonexistent oversight." — Addresses the structural shift in grad school with specific behavioral guidance.

**Social/Relational**: The post's primary function is emotional — support, celebration, commiseration, or in-group connection — rather than information transfer; tone can be warm or mildly snarky (community humor counts).

- *Example 1*: "Congratulations! We are passing defense buddies! I passed yesterday too. And I checked your post history and omg that vegan food! I've been vegan for many many years and never made one thing as gorgeous as your food." — Pure social bonding, zero informational content.
- *Example 2*: "My theory on PI's is they're like mushrooms, feed 'em shit and keep 'em in the dark." — In-group humor that builds community identity around a shared frustration; not actionable, not hostile toward the asker.

**Dismissive/Hostile**: The post expresses frustration, contempt, or condescension toward the original poster in a way that serves no constructive purpose — distinct from in-group humor because it targets a specific person or attacks their legitimacy.

- *Example 1*: "From the bottom of my heart, fuck you. People like you go and cry to the teacher with a sob story to have higher grades... You are not good enough. That's why you feel like you're not good enough." — Direct personal attack, explicitly hostile.
- *Example 2*: "Welcome to grad school? Seems odd for an econ class, but grad classes typically have a lot of reading. If you cant handle 300 pages a week, are you really ready for grad school? Also, you likely have a professor, not a teacher. Grow up a little." — Framed as advice but the actual function is condescension; nothing actionable survives if you strip the contempt.

---

## Hard Edge Cases

**Substantive + Social overlap**: Many posts open with encouragement and close with concrete advice, or vice versa. Example: "You are prioritizing the right things here. Your health and well-being is most important — everything else is secondary. If you need an extension, ask for it, and don't feel bad." The last sentence is actionable; the rest is validation.

*Handling rule*: Label by primary function. Ask: if I removed all the emotional framing, would the post still be useful? If a substantive core survives, label Substantive. If the advice is a single sentence propping up two paragraphs of encouragement, label Social/Relational. When genuinely 50/50, default to Substantive — err toward crediting information when present.

**Social/Relational + Dismissive overlap**: Short, cynical one-liners can read as either in-group humor (Social) or contempt for the asker (Dismissive). Example: "Start telling people you don't know stuff very well. You're learning that no good deed goes unpunished." Is this wry community wisdom or a dismissal?

*Handling rule*: The test is directionality — is the snark aimed *at the community's shared situation* (Social) or *at the specific person asking* (Dismissive)? If the PI mushroom joke appeared as a reply to "my PI is terrible," it's Social. If it appeared as a reply to "am I doing this wrong?" it edges toward Dismissive. When ambiguous, check whether the post would read as hostile to someone who just posted vulnerably.

---

## Data Collection Plan

**Source**: Reddit r/GradSchool via the Pushshift API or Reddit's own API, pulling top-level comments from the past 3 years. Filter to comments with at least 2 upvotes to exclude obvious spam/bot content while keeping low-effort human responses.

**Target distribution**: 200 total examples — aiming for roughly 80 Substantive, 80 Social/Relational, 40 Dismissive/Hostile. Substantive and Social are the dominant modes in this community; Dismissive is rarer but important. The imbalance is intentional and reflects the real distribution.

**If a label is underrepresented after 200 examples**: For Dismissive specifically, search for known high-signal threads (e.g., posts about grade disputes, imposter syndrome complaints, or "am I good enough" posts) where hostile responses are more likely to appear. Targeted thread sampling is preferable to artificially inflating rare classes with borderline cases.

**If Substantive is underrepresented**: Pull from threads with clear informational questions (application advice, methodology questions, program comparisons) rather than venting threads, which skew Social/Relational.

---

## Evaluation Metrics

**Primary metrics**: Per-class F1 score and macro-averaged F1, not accuracy.

Accuracy is insufficient here because the class distribution is imbalanced (~40% Substantive, ~40% Social, ~20% Dismissive). A classifier that labels everything Substantive or Social would achieve ~80% accuracy while completely missing Dismissive — the class that matters most for moderation use cases.

**Per-class F1** catches this: if the model has near-zero recall on Dismissive, that will show up immediately in the Dismissive F1 score even if overall accuracy looks acceptable.

**Macro F1** (unweighted average across classes) treats each class equally regardless of size, which is the right choice here because we care about performance on Dismissive even though it's the smallest class.

**Additionally track**:
- *Confusion matrix*: To understand the specific error patterns — does the model confuse Dismissive with Social/Relational (both short, non-informational)? This is the most expected failure mode and is actionable for relabeling or feature engineering.
- *Precision/recall tradeoff per class*: For a moderation tool flagging Dismissive posts, high recall on Dismissive is more important than high precision — missing a hostile post is worse than a false flag that a human reviewer clears. Tuning the decision threshold accordingly matters.

---

## Definition of Success

**Minimum viable**: Macro F1 ≥ 0.70, with Dismissive F1 ≥ 0.65. At this level the classifier is meaningfully better than a majority-class baseline and catches most hostile content with tolerable false positives.

**Good enough for deployment**: Macro F1 ≥ 0.80, Dismissive recall ≥ 0.75, Dismissive precision ≥ 0.70. This means roughly 3 in 4 hostile posts are flagged, and 70% of flags are correct — a rate where a single human moderator reviewing flagged posts is a sustainable workflow rather than a burden.

**What "useful" looks like in practice**: The classifier surfaces Dismissive posts to a moderator queue and optionally adds a Substantive tag to help users find high-quality answers. It does not auto-remove anything. At F1 ≥ 0.80 the false positive rate is low enough that users receiving incorrect flags don't experience it as harassment. The Social/Relational class is not used for moderation — its main value is analytic (understanding what fraction of community activity is support vs. information exchange over time).

**What would make it not worth deploying**: If Dismissive recall stays below 0.55 after tuning, the tool catches fewer than half of hostile posts while still generating false positives — worse than a simple keyword filter. At that point, the model isn't learning the right signal and would need more data, better features, or label revision before deployment.

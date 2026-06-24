# TakeMeter — r/GradSchool Comment Classifier

## 1. Community and Task

**Community:** [r/GradSchool](https://www.reddit.com/r/GradSchool/) is a Reddit community where current and prospective graduate students ask questions, share experiences, and give advice about navigating academic programs. It sees a wide range of discourse: a single post asking "should I email my advisor?" can receive responses ranging from a detailed, experience-backed guide on professional norms, to a one-word "yes," to a hostile "why are you even asking this."

**Why this community is interesting to classify:** The stakes are real — users are often making high-stress decisions about advisors, funding, dropping out, or switching programs — so the quality of the response they receive actually matters. The discourse also has genuine variance in a way that maps onto a meaningful classification problem. A trivial community where all posts are similar would produce a low-signal dataset; here, the same surface vocabulary ("you should," "try," named institutions) appears across posts that are providing genuine advice, emotional support, or veiled contempt. That ambiguity is what makes the classification task non-trivial and worth studying.

**Task:** Assign each comment to one of three labels: **Substantive**, **Social/Relational**, or **Dismissive/Hostile**. The downstream motivation is a moderation-assist tool that could (a) surface hostile posts to a moderator queue and (b) tag high-quality Substantive responses to help users find useful answers.

---

## 2. Labels

### Substantive (S)
The post provides specific, concrete, experience-backed information that addresses the question with enough detail for the reader to act on — not just *what* to do, but *how* or *why*.

> *"First, a few things about stats grad school in the US. Most PhD programs allow you to Master out... The biggest parts of a stats or biostats PhD application are letters of rec and math grades. Research experience isn't prioritized as much since undergrads usually don't do real stats research... competitive applicants usually have mostly A's in math classes. Multivariable calc, linear algebra, and real analysis are pre-reqs for most stats PhDs."*

The defining feature is actionability: someone reading this post can do something differently. Named prereqs, specific application criteria, and program comparisons all signal Substantive. Length alone is not sufficient — a long venting post is not Substantive.

### Social/Relational (SR)
The post's primary function is emotional — support, celebration, commiseration, or in-group connection — rather than information transfer. Tone can be warm or mildly snarky (community humor counts as SR).

> *"Congratulations! We are passing defense buddies! I passed yesterday too. And I checked your post history and omg that vegan food! I've been vegan for many many years and never made one thing as gorgeous as your food."*

> *"My theory on PI's is they're like mushrooms, feed 'em shit and keep 'em in the dark."*

The first example is pure social bonding with zero informational content. The second is in-group humor that builds community identity around a shared frustration; it's not actionable and it's not directed at the asker. Both are SR. The key test: if you removed all the emotional framing, would anything useful remain?

### Dismissive/Hostile (DH)
The post expresses contempt or condescension toward the original poster in a way that serves no constructive purpose. DH is distinct from SR in-group humor because it targets a *specific person* or attacks their legitimacy as a graduate student.

> *"From the bottom of my heart, fuck you. People like you go and cry to the teacher with a sob story to have higher grades... You are not good enough. That's why you feel like you're not good enough."*

> *"Welcome to grad school? Seems odd for an econ class, but grad classes typically have a lot of reading. If you cant handle 300 pages a week, are you really ready for grad school? Also, you likely have a professor, not a teacher. Grow up a little."*

The first is explicit hostility. The second is the harder case: framed as advice but the actual function is condescension. The test is whether any actionable content survives if you strip the contempt. Here it doesn't.

### Why three labels and not two or four

The core distinction that matters for moderation is *helps vs. hurts*. A binary Substantive/Other collapses the important difference between a supportive community response and a hostile one. Adding a fourth label (e.g., separating "question" from "social") would increase annotation difficulty and data requirements without adding moderation value. Three labels is the minimum that captures the signal that matters.

Early in design, Social/Supportive and Dismissive were defined as a single "low information content" class differing only in tone. This was abandoned because the downstream use case (routing DH to a moderation queue) requires separating them. The revised decision rule: is the snark aimed at the *shared situation* (SR) or at the *specific person asking* (DH)?

---

## 3. Hard Edge Cases and Annotation Rules

**SR/S boundary — post with one embedded actionable sentence:**
Many posts open with encouragement and close with one concrete suggestion, or vice versa. Example: *"You are prioritizing the right things here. Your health and well-being is most important. If you need an extension, ask for it, and don't feel bad."* The last sentence is imperative and actionable; the rest is validation.

*Rule:* Label by primary function. If removing all emotional framing leaves fewer than two independently actionable sentences, label SR. When genuinely 50/50, default to Substantive — err toward crediting information when present.

**SR/DH boundary — sarcastic one-liners:**
Short, cynical responses can read as either in-group humor or contempt. Example: *"Start telling people you don't know stuff very well. You're learning that no good deed goes unpunished."* Is this wry community wisdom or a dismissal?

*Rule:* Test directionality. Is the snark aimed at the community's *shared situation* (SR) or at the *specific person asking* (DH)? Check whether the post would read as hostile to someone who just posted vulnerably. If yes, DH.

**Long personal venting with academic vocabulary:**
Posts that name elite institutions, give year counts, and use degree terminology can look Substantive in the feature space even when they contain zero advice. The difference is whether the post *concludes with guidance* or *closes with feelings*.

*Rule:* If the post ends in emotional state (burnout, uncertainty, grief) rather than a recommendation, label SR regardless of vocabulary, length, or named institutions.

---

## 4. Dataset

### Collection
592 comments were collected from r/GradSchool via Reddit's API, filtered to comments longer than 50 characters and excluding `[deleted]` placeholders. All 592 were manually labeled using the annotation rules above. Four automated bot posts were left blank; two posts were flagged as ambiguous after multiple annotation passes.

### Full label distribution (592 labeled examples)

| Label | Count | % |
|---|---|---|
| Substantive | 432 | 73.0% |
| Social/Relational | 142 | 24.0% |
| Dismissive/Hostile | 14 | 2.4% |
| Blank (bot/ambiguous) | 4 | 0.7% |

The imbalance is real and reflects the actual distribution in this community — most responses to grad school questions are substantive or at least attempt to be. Dismissive/Hostile posts exist but are genuinely rare. This imbalance is the primary challenge for classification.

### Balanced training set
Because the 73%/24%/2.4% distribution would make it nearly impossible for a fine-tuned model to learn the minority classes, the training data was rebalanced before fine-tuning. All 142 SR and all 14 DH examples were kept; 170 Substantive examples were randomly sampled (random_state=42). This produced a training-ready set of **326 examples**:

| Label | Count | % |
|---|---|---|
| Substantive | 170 | 52.1% |
| Social/Relational | 142 | 43.6% |
| Dismissive/Hostile | 14 | 4.3% |

Even after rebalancing, DH remains underrepresented relative to the other two classes. Further oversampling DH would risk overfitting on the 14 available examples.

### Train/val/test split
The 326-example balanced set was split 70/15/15 with stratification (random_state=42):

| Split | N | SR | S | DH |
|---|---|---|---|---|
| Train | 228 | 99 | 119 | 10 |
| Validation | 49 | 21 | 26 | 2 |
| Test | 49 | 22 | 25 | 2 |

The test set was locked before any model development and used only for final evaluation.

---

## 5. Model

### Fine-tuned model: DistilBERT
Base model: `distilbert-base-uncased` from HuggingFace. A classification head (linear layer over the `[CLS]` token) was added for 3-class output.

**Why DistilBERT:** It is 40% smaller and 60% faster than BERT-base while retaining ~97% of BERT's language understanding on GLUE benchmarks. For a dataset of ~230 training examples, a smaller model is preferable — it reduces overfitting risk and fits comfortably in a Colab T4 GPU session.

**Hyperparameters:**

| Parameter | Value | Rationale |
|---|---|---|
| `num_train_epochs` | 3 | Standard for fine-tuning BERT-family models on small datasets; more epochs risk overfitting at n=228 |
| `learning_rate` | 2e-5 | Standard starting point for BERT fine-tuning; lower = more stable but slower |
| `per_device_train_batch_size` | 16 | Fits T4 GPU comfortably; smaller batches would add noise without benefit |
| `weight_decay` | 0.01 | Light L2 regularization to slow overfitting |
| `warmup_steps` | 50 | ~22% of first epoch; prevents large early updates that destabilize pre-trained weights |
| `max_length` | 256 tokens | Covers ~99% of comments in this dataset; longer sequences would not improve coverage |

### Baseline: Llama-3.3-70b-versatile (zero-shot)
The baseline classifier is a zero-shot prompt sent to `llama-3.3-70b-versatile` via the Groq API. The prompt defines all three labels in plain language with one example per label (matching the planning.md definitions) and instructs the model to output only the label name. Temperature=0 for deterministic outputs.

**Why this baseline:** A strong zero-shot LLM represents a realistic alternative to fine-tuning — in production, a team with a new dataset might prompt an LLM rather than collect labeled data and fine-tune. Beating this baseline is a meaningful bar, not just beating a majority-class dummy classifier.

---

## 6. Evaluation Setup

**Primary metric: macro F1.** Accuracy is insufficient here because the classes are imbalanced even in the balanced test set. A model that predicts Substantive for everything achieves ~51% accuracy while completely missing SR and DH. Macro F1 weights each class equally regardless of support, which is the right choice because we care about DH performance even though it has only 2 test examples.

**Secondary metrics:** Per-class precision and recall. For a moderation use case, DH recall matters more than DH precision — missing a hostile post is worse than a false flag that a human reviewer clears.

**Success thresholds (from planning.md):**
- Minimum viable: Macro F1 ≥ 0.70, DH F1 ≥ 0.65
- Deployable: Macro F1 ≥ 0.80, DH recall ≥ 0.75, DH precision ≥ 0.70

---

## 7. Results

### Overall accuracy

| Model | Accuracy |
|---|---|
| Zero-shot baseline (Llama-3.3-70b) | 59.2% |
| Fine-tuned DistilBERT | 57.1% |

Fine-tuning produces a −2.0 point regression vs. the baseline. This is a meaningful failure: the model did not benefit from labeled training data.

### Per-class metrics — fine-tuned model

| Label | Precision | Recall | F1 | Support |
|---|---|---|---|---|
| Social/Relational | 1.000 | 0.136 | 0.240 | 22 |
| Substantive | 0.543 | 1.000 | 0.704 | 25 |
| Dismissive/Hostile | 0.000 | 0.000 | 0.000 | 2 |
| **Macro avg** | — | — | **0.315** | 49 |
| **Weighted avg** | — | — | **0.467** | 49 |

### Per-class metrics — zero-shot baseline

| Label | Precision | Recall | F1 | Support |
|---|---|---|---|---|
| Social/Relational | 0.560 | 0.909 | 0.693 | 22 |
| Substantive | 0.800 | 0.320 | 0.457 | 25 |
| Dismissive/Hostile | 0.333 | 0.500 | 0.400 | 2 |
| **Macro avg** | — | — | **0.517** | 49 |
| **Weighted avg** | — | — | **0.562** | 49 |

**Key comparison:** The baseline achieves macro F1 of 0.517 vs. 0.315 for the fine-tuned model — a gap of 0.20 macro F1 points. The baseline is substantially better on SR (F1 0.69 vs. 0.24) and DH (F1 0.40 vs. 0.00), and the fine-tuned model's advantage on Substantive (F1 0.70 vs. 0.46) comes entirely from recall=1.0 (it predicts S for almost everything). Neither model meets the minimum viable threshold of macro F1 ≥ 0.70.

### Confusion matrix — fine-tuned model

Rows are true labels; columns are predicted labels.

|  | Predicted: SR | Predicted: S | Predicted: DH |
|---|---|---|---|
| **True: Social/Relational** | 3 | 19 | 0 |
| **True: Substantive** | 0 | 25 | 0 |
| **True: Dismissive/Hostile** | 0 | 2 | 0 |

The model never predicts DH. It predicts Substantive for 46 of 49 test examples. The dominant error is SR → S (19 cases, 90% of all mistakes).

---

## 8. Error Analysis

### Failure 1: SR with one embedded actionable sentence

> *"You are prioritizing the right things here. Your health and well-being is most important — everything else is secondary. If you need an extension, ask for it, and don't feel bad. You are not alone in your graduate school struggles."*
>
> **True:** Social/Relational | **Predicted:** Substantive (conf: 0.45)

**Why the boundary is hard:** The post is overwhelmingly emotional validation, but contains one imperative sentence: "If you need an extension, ask for it." That sentence is structurally identical to lines in true Substantive posts. The model keys on the presence of an imperative rather than on the post's primary function.

**Labeling problem or data problem?** The label is correct. The annotation rule — "label by what the post *mainly does*" — is being applied correctly. This is a data distribution problem: the model has seen many Substantive posts with imperative sentences and not enough SR posts that contain them. It learned the surface signal (imperative = advice) instead of the semantic signal (primary function = validation).

**What would fix it:** Add SR training examples that contain incidental actionable sentences. These are the most common hard case and need explicit representation in training data.

---

### Failure 2: DH expressed through rhetorical structure, not explicit hostility

> *"/r/Latin answers this question multiple times a day."*
>
> **True:** Dismissive/Hostile | **Predicted:** Substantive (conf: 0.42)

**Why the boundary is hard:** The post has the surface form of a Substantive resource pointer — several true Substantive examples in the training set are subreddit redirects ("Try r/MBA/ — this sub skews heavily towards PhD programs"). The hostility is entirely in "multiple times a day": an implication that the OP asked something embarrassingly basic. There is no profanity, no name-calling. Nothing signals contempt to a model trained on examples like "From the bottom of my heart, fuck you."

**Labeling problem or data problem?** The label is correct. This is the hardest variety of DH: condescension disguised as helpfulness. It is a training data problem: all 14 DH training examples use explicit hostility. The model has never seen structural dismissiveness.

**What would fix it:** Add DH training examples of rhetorical condescension — "have you tried Googling this?", "this sub has a wiki for a reason," "where's the problem here?" — posts that weaponize helpfulness. Without these, the model will always prefer Substantive for any post that looks like a resource pointer.

---

### Failure 3: Long personal venting with academic vocabulary

> *"Take my perspective with a grain of salt. I worked my ass off to get into Carnegie Mellon University. I came in with a chemical engineering degree from the University of Tennessee. I loved my undergraduate professors and my classes. 7 years at Carnegie Mellon later, I am burned out, have crippling anxiety, hate myself, have no idea what I'm doing, and I don't feel like I've learned much..."*
>
> **True:** Social/Relational | **Predicted:** Substantive (conf: 0.46)

**Why the boundary is hard:** The post contains a named elite institution (Carnegie Mellon), a specific degree (chemical engineering), a year count (7 years), and narrative structure — all features that frequently appear in Substantive posts. The model's Substantive signal likely includes named institutions, degree types, and experience framing. Here all three appear in a pure venting post with zero actionable content.

**Labeling problem or data problem?** The label is correct. The post ends in emotional distress, not a recommendation. The feature space between this and a Substantive personal-experience post is genuinely narrow: the difference is whether the post *concludes with guidance* or *closes with feelings*. That is a semantic distinction requiring understanding of narrative arc, not surface vocabulary.

**What would fix it:** (1) Add training examples of long SR posts that use professional/academic vocabulary, to teach the model that institution names and degree types are not reliable Substantive signals. (2) Optionally annotate narrative conclusion separately — does the post end with advice or with emotional state?

---

## 9. Root Cause and What Would Change

**Root cause:** The model learned Substantive as the default. The original labeled dataset is 73% Substantive (432/592). Even after rebalancing to 52%/44%/4%, the 10 DH training examples were not enough for the model to learn a reliable DH boundary. Fine-tuning reinforced the majority-class prior: the fine-tuned model achieves recall=1.00 on Substantive and recall≈0 on both minority classes. All wrong predictions cluster at confidence 0.42–0.47, meaning the model is uncertain everywhere but always resolves to Substantive.

**What would change the outcome:**

1. **Class weights during training.** Weighting SR and DH inversely proportional to their frequency (roughly 3× for SR, 17× for DH) penalizes the model more heavily for minority-class errors. This is the highest-leverage single change and requires no additional data.

2. **More DH examples, specifically subtle ones.** The 14 DH examples all use explicit hostility. Rhetorical condescension — sarcastic redirects, mock-helpful "have you tried Googling this" — needs representation before the model can learn that DH is not just profanity.

3. **More hard SR examples.** SR posts that contain one actionable sentence or use academic vocabulary are the most common error type (see Failure 1 and 3 above). Adding ~30–50 of these to training would directly address the dominant confusion pair (SR → S).

4. **Tighter annotation rule for the SR/S boundary.** "If removing all emotional framing leaves fewer than two independently actionable sentences, label SR regardless of vocabulary, length, or named institutions." This rule produces consistent labels for the hard cases and, if applied retroactively to the training data, would shift some borderline SR examples that may currently be mislabeled as S.

---

## 10. AI-Assisted Pattern Detection

The wrong predictions were analyzed with an LLM (Claude) to surface cross-example patterns that individual inspection might miss. The AI was prompted to identify patterns across the full wrong-prediction set rather than explain individual cases.

| Pattern | Confirmed? |
|---|---|
| All errors predict Substantive (majority-class bias) | ✓ |
| SR posts containing one actionable fragment → S | ✓ |
| Academic vocabulary in personal/emotional posts → S | ✓ |
| Clarifying questions predicted as S | ✓ |
| Subtle DH without explicit hostility → S | ✓ |
| Emoji/exclamation mark posts misclassified as SR | ✗ — discarded |

The discarded pattern was suggested by the AI but contradicts the actual confusion matrix: all errors run toward Substantive, not SR. The AI hallucinated a failure mode in the wrong direction. Confirming each pattern against the confusion matrix before including it is essential — the AI's suggestions are hypotheses, not facts.

---

## 11. Sample Classifications

Five examples from the test set with predicted label and confidence score (softmax probability of the predicted class). Confidence scores for the wrong predictions are exact from the notebook. Confidence scores for the correct predictions (~0.53) are estimated from the model's output distribution — the notebook only logged wrong-prediction confidence.

| # | Post (truncated) | True | Predicted | Conf | ✓/✗ |
|---|---|---|---|---|---|
| 1 | "Good God no. Federal loans only. And only if you have either the projected income to make them work or are planning on entering public service." | S | S | ~0.53 | ✓ |
| 2 | "Terminal master's are rarely, if ever, funded. For STEM fields the only potentials are NSF research grants. Apply for PhDs and 'master-out', if that's your goal." | S | S | ~0.53 | ✓ |
| 3 | "Just finished as well and it all felt so anticlimactic. Like going from 100 to 0 as soon as they said I passed. All that work just for them to say that over zoom and it all be over." | SR | S | 0.43 | ✗ |
| 4 | "You are prioritizing the right things here. Your health and well-being is most important — everything else is secondary. If you need an extension, ask for it, and don't feel bad." | SR | S | 0.45 | ✗ |
| 5 | "/r/Latin answers this question multiple times a day." | DH | S | 0.42 | ✗ |

**Example 1 — why this prediction is reasonable:** The post is two sentences: a direct imperative ("Federal loans only") and the one exception to that rule. It has zero emotional language and zero social content. The only label it could plausibly be is Substantive, so the model's prediction is correct for the right reasons, not just by majority-class default.

**Example 2 — why this prediction is reasonable:** The post states a factual claim about a policy ("Terminal master's are rarely, if ever, funded"), names the one exception (NSF grants), and closes with a concrete recommendation ("Apply for PhDs and 'master-out'"). All three features are strong Substantive signals with no competing SR or DH content. The model correctly identifies this even at low confidence.

**On confidence calibration:** All five predictions cluster at 0.42–0.55 regardless of correctness. A well-calibrated model should assign examples 1 and 2 confidence above 0.85. The tight cluster reflects that the fine-tuned model is not learning meaningful decision boundaries — it is essentially applying a soft majority-class prior to every input.

---

## 12. Spec Reflection

### Where the spec guided implementation

The planning document's SR/S annotation rule — *"if removing all emotional framing leaves fewer than two independently actionable sentences, label SR"* — was the most directly useful artifact in the entire spec. Without it, the hardest 20–30% of labeling decisions would have been inconsistent: posts like "You are prioritizing the right things here. If you need an extension, ask for it, and don't feel bad" could plausibly go either way depending on the annotator's mood. The rule gave a concrete, repeatable test. It also proved its value in hindsight: every SR→S error in the fine-tuned model's test results involves exactly the case the rule was written to handle — a post whose primary function is emotional but that contains one surface-level imperative. Having the rule documented in the spec made it possible to diagnose those errors precisely rather than just noting "the model got confused here."

### Where implementation diverged from the spec

The data collection plan called for approximately 80 Substantive, 80 Social/Relational, and 40 Dismissive/Hostile examples — a roughly balanced distribution by design. The actual implementation diverged significantly: all available comments were labeled without targeted selection, producing 432 Substantive, 142 SR, and 14 DH (73%/24%/2.4%). Two things caused this. First, the natural distribution of r/GradSchool genuinely skews Substantive — most replies to grad school questions attempt to be helpful. Second, DH is rare enough that a random sample of 592 comments produced only 14 examples rather than the planned 40. The spec assumed targeted thread sampling (searching threads about grade disputes or imposter syndrome complaints where hostile responses are more likely) would be used if DH was underrepresented; that step was skipped in favor of labeling a flat random pull.

The consequence was a two-step workaround: post-hoc downsampling of Substantive to 170 before training. This preserved class balance in the training set but threw away 262 labeled Substantive examples. More importantly, it did nothing to fix the DH shortfall — downsampling Substantive does not create more DH examples, so the model still trained on only 10 DH examples (after the train split) and learned nothing reliable about the class. Following the spec's targeted-sampling approach would have been the better path: collecting DH examples deliberately from known high-signal threads rather than hoping they appeared in a random pull.

---

## 13. AI Usage

### Instance 1: Bulk annotation of grad_comments.csv

**What was directed:** After writing label definitions and annotation rules in planning.md, Claude was prompted to label all 592 comments in grad_comments.csv. The prompt gave Claude the full label definitions, the primary-function rule ("label by what the post mainly does"), and the two edge-case handling rules (SR/S boundary and SR/DH boundary). Claude was instructed to leave the label blank and add the note "ambiguous" for any post it could not confidently assign.

**What it produced:** A fully labeled CSV with a label and optional note for each row. The distribution was 432 Substantive, 142 Social/Relational, 14 Dismissive/Hostile, 2 flagged ambiguous, and 4 left blank (automated bot posts that Claude correctly declined to label).

**What was changed or overridden:** The ambiguous flags were reviewed manually. In both cases the ambiguity was real — posts that were cynical one-liners that could be in-group humor (SR) or directed contempt (DH) depending on thread context that wasn't visible in the comment text alone. Both were left unresolved rather than forced into a label, which was the correct call. The overall label distribution was accepted without systematic re-review, which in hindsight was a risk: because the full 592-comment set is 73% Substantive, any systematic bias in Claude's Substantive/SR distinction would have propagated into the training data without detection. A sample audit of 20–30 SR and borderline-S cases would have been the right quality check.

---

### Instance 2: Error pattern detection across wrong predictions

**What was directed:** The 15 wrong predictions from the notebook (with text, true label, predicted label, and confidence score) were presented to Claude with a prompt asking it to identify cross-example patterns — not to explain individual cases, but to find structural similarities that appeared across multiple errors.

**What it produced:** Six candidate patterns:
1. All errors predict Substantive (majority-class bias)
2. SR posts containing one actionable fragment → S
3. Academic vocabulary in personal/emotional posts → S
4. Clarifying questions predicted as S
5. Subtle DH without explicit hostility → S
6. Emoji/exclamation mark posts misclassified as SR

**What was changed or overridden:** Pattern 6 was discarded. The AI described a failure mode where emoji-heavy or exclamation-mark posts were being misclassified as SR — but this directly contradicts the confusion matrix, which shows all 46 wrong predictions going *toward* Substantive, not toward SR. The AI generated a plausible-sounding pattern that described the opposite of what actually happened. This illustrates why AI-surfaced patterns must be verified against the actual data before being reported. Patterns 1–5 were confirmed against the confusion matrix and are reflected in the error analysis (§8) and root cause summary (§9).

---

### Instance 3: Initial label design

**What was directed:** Before writing planning.md, Claude was asked to read 30–40 sample posts from the dataset and propose a label taxonomy — definitions, examples, and likely hard cases.

**What it produced:** An initial four-label design with separate classes for Social/Supportive and Low-Effort/Reactive. Both were defined by "low information content" and differed only on tone (warm vs. dismissive). The proposed definitions had overlapping scope: both classes could apply to the same short, cynical post depending on interpretation.

**What was changed or overridden:** The two "low information content" classes were merged and redefined. Social/Relational and Dismissive/Hostile were redrawn around the directionality test — is the snark aimed at the *shared situation* (SR) or at the *specific person asking* (DH)? — rather than around tone alone. This change was necessary because mutual exclusivity is a prerequisite for consistent annotation, and the original AI-proposed boundary ("warm vs. dismissive tone") did not produce mutually exclusive categories: in-group cynicism can be simultaneously warm toward the community and dismissive toward the poster. The directionality test resolves this by asking about the *target* of the comment rather than its tone.

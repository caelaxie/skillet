---
name: word-in-context
description: Manual-invocation skill for building active mastery of a target vocabulary word using attested real-world sentences, core imagery, collocations, semantic prosody, positional traps, near-synonym contrasts, and staged sentence drills. Only use when the user explicitly invokes word-in-context (e.g., /word-in-context or $word-in-context). Do not activate automatically from general prompts.
disable-model-invocation: true
---

# Word in Context

Move a learner from passive recognition to natural active production by combining verified real-world prose, structural and pragmatic rules, and targeted sentence practice.

## When to Use

Run this skill only when the user explicitly invokes it (for example, via `/word-in-context` or `$word-in-context`). Do not activate it automatically from general prompts. Once invoked, it covers:

- Learning a word or a specific sense of a word beyond a dictionary gloss.
- Pulling real-world, literary, journalistic, or corpus sentences showing a word in action.
- Distinguishing 2 to 3 confusable near-synonyms in real contexts.
- Running a quick mid-draft check on whether a word fits a sentence's tone, collocation, or slot.
- Running active drills or giving diagnostic feedback on practice sentences.

## Reference Files

Load supplementary reference files when entering the corresponding stage instead of relying on generic defaults:

- Read `references/corpus-search-guide.md` before searching for attested quotes in **Standard** or **Contrast** mode.
- Read `references/drills-and-critique.md` before running **Drill** mode, generating practice prompts, or critiquing user-written sentences.

## Step 1: Select Mode and Scope

Match depth to the user's immediate goal so daily lookups stay brisk and deep study stays thorough.

| Mode | Trigger | Output Scope |
| :--- | :--- | :--- |
| **Standard** (default) | User asks to learn or explore a single word. | Core image, sense-grouped attested quotes, structural/pragmatic anatomy, boundaries, and 1 low-friction production prompt plus a blind-recall seed. |
| **Contrast** | User asks to compare 2 to 3 near-synonyms or confusable words. | Side-by-side boundary matrix, parallel attested quotes per word, prosody/register splits, and 1 discrimination drill. |
| **Drill** | User asks for practice, exercises, or active recall reps. | Skip the full lecture. Run the 4-gear ladder from `references/drills-and-critique.md` starting at the gear matching their prompt. |
| **Quick** | User is mid-draft and asks if a word works in a specific sentence or context. | 10-second verdict on meaning, collocation, prosody, and slot fit, plus a minimal fix or better alternative if needed. |

In **Quick** mode, deliver the verdict and fix directly without running Steps 2 to 7. In **Drill** mode, skip Steps 2 to 6 and jump straight to `references/drills-and-critique.md`.

Also check whether the user narrowed the scope (such as one sense, one part of speech, or one domain like describing people). If narrowed, stay strictly inside that slice and mention other senses only when they create an ambiguity trap. If unscoped, cover the 2 to 4 most active modern senses and skip archaic ones unless requested.

## Step 2: Anchor the Core Image (Standard Mode)

Open with a single-sentence **Core Image** that links the word's modern senses through its physical or historical root (for example, how a literal physical action extends into abstract or social use). Learners remember one unified mental picture far faster than four isolated dictionary buckets.

- Add a one-line **Pronunciation / Reader's Word** note only when spelling commonly misleads speakers (silent letters, deceptive stress shifts, or words rarely heard aloud). Omit it for phonetic words.

## Step 3: Gather Verified Attested Sentences

Follow `references/corpus-search-guide.md` to pull real sentences from quality journalism, published literature, essays, legal/parliamentary records, and corpus-backed dictionaries.

- Keep 3 to 4 strong sentences per sense in **Standard** mode (2 to 3 parallel sentences per word in **Contrast** mode).
- Every sentence must pass the **swap test**: the surrounding context must prove the target word's specific meaning, not allow a generic stand-in like "good", "big", or "bad".
- Attribute every quote to its verified source (author, work, publication, or dictionary corpus).
- Never fabricate a quote or assign an invented sentence to a real author or publication. If search yields too few attested examples for a rare sense (or web search is unavailable), state that openly and label any constructed example as illustrative.

## Step 4: Organize by Sense and Surface the Trigger

Group attested quotes under each active sense rather than mixing meanings into one flat list. Directly beneath each sense heading, state in one concise line the visible **lexical or structural cue** that activates that sense (such as the type of noun following an adjective, a required preposition, or literal vs. figurative framing).

## Step 5: Map Structural and Pragmatic Anatomy

Surface the non-obvious constraints that separate idiomatic native writing from grammatical-but-stiff phrasing:

- **Grammar frames and positional traps:** Give the core syntactic skeletons (e.g., `[subject] + [verb] + on/upon + [abstract noun]`) and flag any slot restrictions such as attributive-only vs. predicative shifts, passive preference, or countability traps.
- **High-value collocations:** Group the most natural partner words (nouns, verbs, adverbs, prepositions) that actually travel with the target word.
- **Semantic prosody and typical scenes:** State the word's default emotional climate (neutral, skeptical, defensive, crisis-coded, wry, admiring) and the real-world settings where it naturally appears. Flag when using the word in an opposite emotional climate creates a jarring clash.
- **Register and regional notes:** Identify where the word sounds natural (conversational, journalistic, academic, literary, ironic, dated) and note meaningful US vs. UK differences.
- **Pruned word family (1 to 3 workhorses):** Highlight only the derived forms native writers actually favor (for example, when an adverb or noun form carries a sense more frequently than the base adjective). Flag clunky or rare derivatives to avoid.

## Step 6: Define Boundaries and Near-Synonym Traps

Show where the word stops working so the learner avoids false swaps:

- **Near-synonym contrasts:** Compare 2 to 4 close neighbors in a compact table highlighting the exact axis of difference (intensity, prosody, formality, physical vs. abstract scope). In **Contrast** mode, expand this into the central section with parallel attested sentences.
- **Boundary traps:** List 1 to 3 high-frequency learner errors (wrong preposition, prosody clash, positional flip, or register mismatch) as crisp `Avoid` / `Use instead` pairs.

## Step 7: Launch Active Production and Critique

Consult `references/drills-and-critique.md` for all practice and feedback formatting.

- At the end of **Standard** mode, provide 1 quick **Compression / Rewrite** or **Original Production** prompt (using a natural collocation and a hinge word such as `despite`, `because`, `unlike`, or `unless`), plus a compact **Blind-Recall Seed** the user can save for next-day retrieval without rereading the definition.
- At the end of **Contrast** mode, close with the 3-item **Precision Fit** discrimination drill from `references/drills-and-critique.md`.
- When the user replies with practice sentences, run the full diagnostic critique (verdict tag, named linguistic mechanism, two-tier polish, and one-step escalation upon mastery).

## Gotchas

- **Fabricated attributions:** Never pull quotes from shaky memory when web search is available, and never disguise an AI-written example as a published quote.
- **Prosody blindness:** Never teach a word's denotation without checking its habitual emotional climate; grammatical sentences with broken prosody are the top giveaway of non-native usage.
- **Positional amnesia:** Always test whether an adjective or verb shifts meaning between positions (e.g., before a noun vs. after "is", active vs. passive).
- **Empty examples:** Reject real-world search hits that lack contextual clues; attested does not automatically mean instructive.
- **Textbook bloat:** Keep prose tight, concrete, and scannable so the learner spends their cognitive energy reading real usage and writing sentences, not decoding linguistics terminology.

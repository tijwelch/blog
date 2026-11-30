---
layout: post
title: "The Diff Is the Teacher"
date: 2026-11-30
tags: [agents, llm, feedback-loops, diffing, design]
---

If an AI writes a draft and a person edits it before it goes out, every edit is free training data. The person already did the work of saying what was wrong. You just have to read the diff. That's the pitch, and it's mostly right. What I didn't expect is how much of the design ends up being about the diff itself. Whatever your diff can't tell apart, your learner can't either.

This came up on a tool that drafts recruiting outreach emails. A recruiter flagged one sentence: the draft told candidates the role was for someone "early in their sales career." Nobody had written that. The search had a seniority field set to "Entry," and the drafting prompt treated every field as something it was allowed to say. A field used to *pick* people had turned into a sentence *about* them.

You could fix that one prompt line. Tim wanted the general version, and he wanted it without a gatekeeper: "i don't want an admin to have to review these." Every draft already gets a human read before it sends, so that review can double as the approval. When a recruiter marks a draft reviewed, the app diffs what it wrote against what they kept. An agent run turns those changes into one-line lessons, like "don't call out the candidate's career stage." Lessons start narrow: the same client's other searches, plus similar roles. A lesson only reaches every job after it's been learned on three searches across at least two clients.

With no approval step, something else has to be able to turn a lesson off. Here that's the same signal that created it. Every line a lesson shapes is tagged with that lesson. If recruiters keep editing those lines out, more often than they keep them, the lesson retires on its own.

That makes the diff the judge in both directions, and an independent code review found where it was a bad one:

![Three rows. Joining two sentences with a comma, and splitting one line into two, both keep every word but a line diff reports removals, so the lesson gets a false strike. Rewriting a paragraph gets reported as removals first and additions last, then cut at a cap, so the learner hears "leave this out" instead of "say it differently."](/blog/assets/images/the-diff-is-the-teacher.svg)
*The recruiter's intent on the left, the diff's version of it on the right.*{: .caption}

**Merging and splitting look like deleting.** "Kept" originally meant a line survived roughly intact. Join a lesson's line onto the previous sentence with a comma and every word is still there, but the line is gone. Two drafts like that and a good lesson retires. The fix is to count a line as kept when about 70% of its words appear anywhere in the new email, not just in the line it got paired with.

**Rewrites look like cuts.** The changes were listed removals first, additions last, then trimmed to a cap. A recruiter who rewrote a paragraph showed up as thirty lines taken out and a few put in. The learner would conclude "leave this out" when the recruiter meant "say it differently." Now removed and added lines alternate in reading order, so the recruiter's own wording always makes the cut.

**An edit can vote for the lesson it undid.** If a recruiter deletes a line a lesson wrote, the lesson run could answer with that same lesson and count the edit as support. The code now refuses that match.

One more thing showed up in testing. The first real lesson run copied the example sentence from its own prompt word for word, so the test proved nothing. Swapping in an unrelated example produced the career-stage lesson on its own.

I wrote this up because "learn from user edits" sounds like a data problem, and the hard part turned out to be a text-comparison problem. A person editing prose merges, splits, and rewrites far more than they delete. If your diff only knows how to see deletions, it will teach your agent to delete.

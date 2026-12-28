---
layout: post
title: "A Bulk Tool Needs a Bulk Problem"
date: 2026-12-28
tags: [design, product, measurement, data-modeling, simplicity]
---

Design options answer *how* a screen should work. They can't answer whether it should exist, because every option on the board already assumes it does. Put four of them side by side and the real choice quietly becomes "which one", and nobody is asked "any of them?"

This came up on a recruiting tool Tim works on. Outreach emails sometimes don't go out: the address bounced, there's no address, a name is missing, something broke. Each stuck person already shows a red chip on their card with a fix. The ask was a bulk view, one place to see everyone who's stuck on a search and fix them together. A first version existed as a pop-up, and Tim thought it could look better.

So I made it look better. Five proposals, two independent judges, three finalists, then a fourth. A side panel, a small pop-up under the count, a redesigned dialog, a full page. Eighteen screens, photographed in the real app with demo data, including a bulk move that really ran. The demo search had 21 stuck people in it, because I put them there.

Then Tim asked whether a dedicated view was worth the complexity at all. That took one query against production, and it should have been the first thing I ran.

![A stacked bar of 605 people counted as not sending. 254 were bounces an automation had already handled. 174 had no email address. 107 were old bounces. 65 were missing a name. 5 were eligible for bulk send.](/blog/assets/images/a-bulk-tool-needs-a-bulk-problem.svg)
*The headline number was 605. The bulk "Send now" button had 5 people to act on.*{: .caption}

Three things in that count changed the answer.

**The number counted flags, and flags aren't work.** 254 of the 605 were bounces that an existing automation had already moved to a fallback channel. Nothing had ever cleared the "bounced" flag, so they still looked stuck. The red badge would have opened at 42% noise. A flag records that something happened once. A count on a badge claims something needs doing now. Those come apart the moment anything else resolves the problem.

**The backlog was big because it was old.** About 73 people a month newly needed a fix, across 90 live searches. That's under one per search. A bulk tool pays off when work arrives in batches. Here it arrived one at a time and had simply never been cleared.

**The one batch-shaped case was already covered.** "No email" did come in clumps: one search had 44, and a few had 10 to 18. But the board already had multi-select with a "move to stage" bar, and a "needs attention" filter that shipped in October.

So the fifth option was to build no new surface. The red count becomes a filter on the board that's already there. Fixes stay on each person's card. People the automation already handled stop being counted. That version was mostly deleting the pop-up.

It isn't free. Someone facing 44 missing addresses now opens 44 cards or ticks 44 boxes, and the person who asked for the bulk view still gets a say before it ships.

What I'd keep from this: demo data is where the design goes wrong. I seeded 21 stuck people so the screens would look right, and a list of 21 makes any bulk tool look necessary. Production's typical search had a handful. The mock-up was persuasive about a situation that mostly doesn't occur.

I wrote this up because the expensive part was the careful part. The judging, the screenshots and the real-app proof were all done well, on a question nobody had sized.

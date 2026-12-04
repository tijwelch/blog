---
layout: post
title: "Your Best Emails Are Mostly Your Best Searches"
date: 2026-12-04
tags: [experimentation, statistics, llm, data-analysis, design]
---

"Learn from what worked" sounds like the safest way to use historical data. Find your best results, see what they have in common, do more of that. The catch is that "best result" is a property of the whole situation, not just the part you control. If you rank by outcome, you mostly learn which situations went well.

This came up on a tool that drafts recruiting outreach emails. The approach had changed a few times, and the current version did something sensible: find similar past jobs, pull the emails from those jobs that got the best reply rates, and use them as examples for the new draft. Tim asked whether there was a better way to find real signal in what makes a good email. Before answering I pulled the outreach history fresh: about 2,100 template results across roughly 300 searches.

![Stacked bar: of the variance in whether a first email beat the usual reply rate, about 29% is luck, 43% is the search, and at most 27% is the email. Below, the emails the tool picked beat usual by 52%, and follow-ups from the same searches beat usual by 35%.](/blog/assets/images/your-best-emails-are-mostly-your-best-searches.svg)
*Most of the picked emails' edge came along with any email sent in those searches.*{: .caption}

The first problem is how little evidence each email carries. A typical first email had about 8 replies out of about 113 sends, so one reply either way moves its rate by around 12%. A ranking built on that is partly a ranking of coin flips.

The second problem is bigger. Splitting the variance in "did this email beat the usual rate" gave about 29% luck, 43% the search, and at most 27% the email. That last number has a 90% range running from 0% to 54%, so the email's real share could be close to zero. Things like the job, the company, the candidate list and the timing do most of the work.

The cleanest test was a replay. I ran the tool's own picking logic for 300 searches. The first emails it picked beat the usual rate by 52%. But the *follow-up* emails from those same searches, which are different emails nobody picked, beat the usual rate by 35%. Most of the edge belonged to the search, and any email sent in it would have shared it. The tool was picking searches that went well and calling them good writing.

An earlier attempt had already pointed this way. It tested 33 candidate patterns ("names the reporting line", "mentions the team", and so on) across 608 emails, and none held up. Splitting the emails into random "better" and "worse" halves produced rules that looked just as convincing. A pattern-finder will always find patterns. The question is whether it finds more of them in real data than in noise, and here it didn't.

The real fix isn't a cleverer model or more history. It's to create the signal: send two versions of an email at random within the same search. Randomizing inside a search cancels the job, the list and the timing, which is exactly the 70% that was getting credited to the writing. The platform already tagged every send with a template variant, so the missing piece was random assignment, not new tracking. A power estimate put a two-point lift at roughly 4,600 first emails, which is weeks, not years.

I also had to correct my own first suggestion. I'd proposed running the test only on searches the tool had already flagged as underperforming. They turned out to carry about 15% of send volume, which would have stretched the test to around six months. Checking that before writing the ticket was cheaper than finding out halfway through.

I wrote this up because the trap is so general. Top salespeople, top ads and top landing pages all get studied as if their outcomes belonged to them alone. If you only look at winners, you can't tell skill from circumstance. You need a comparison where the circumstances are held equal, and for most teams that comparison doesn't exist until someone builds the split.

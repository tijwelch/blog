---
layout: post
title: "\"New\" Is a Moment, Not a Property"
date: 2026-12-11
tags: [rollouts, feature-flags, data-modeling, automation, design]
---

"Only do this for new records" is one of the most common rollout rules there is, and almost no schema can express it. Nothing in a row says *new*. What you have are stand-ins: it looks untouched, or it was created recently. Each stand-in is wrong for a different group of records, and you find out which group on the day you switch the thing on.

This came up on a tool that drafts recruiting outreach emails. It had been running in dry-run mode for weeks, and Tim wanted to turn on real writes for new jobs. I listed the two switches and asked for a go-ahead. He asked a better question first: "are you positive this won't touch any existing jobs"

I wasn't. The tool picked jobs **by state**: active, still on the default templates, nothing sent. That's a fair description of a job that just opened. It also describes a job that opened in September and that nobody ever got around to. So I checked all 94 active jobs one at a time. 82 were permanently out of reach, a handful more couldn't be written for other reasons, and three were old jobs that looked exactly like new ones. Three out of 94 is the kind of number a spot check never finds.

The obvious fix is a date: only draft jobs **created after the release**. I built that, tested it, and sent it to an independent review. The review found what the date gets wrong. In this system a job is created as *pending* while the sales deal is still open, and only goes active once the deal is won. 22 jobs were sitting in pending, all created before the cutoff. Under a creation-date rule none of them would ever be drafted, and they were the exact jobs the feature was for.

![A table of three kinds of job against three rules. By state: the old-but-untouched job is wrongly drafted. By date: the job created early that starts later is wrongly skipped forever. By snapshot: all three come out right.](/blog/assets/images/new-is-a-moment-not-a-property.svg)
*Each stand-in for "new" fails on a different row. The saved list doesn't.*{: .caption}

So the state rule lets old things through, and the date rule locks new things out. Both fail for the same reason: they try to derive "existing" from a column, when what Tim meant was simpler than any column. Existing means *here when I flipped the switch*. That's a fact about one moment, and the only way to keep a fact about a moment is to write it down when it happens.

The version that shipped does that. The release's migration saves the IDs of every job active at that instant, and the hourly pass skips those forever. In shape:

```sql
-- runs once, at deploy
UPDATE settings
SET grandfathered_job_ids = (SELECT array_agg(id) FROM jobs WHERE status = 'active');
```

It's a list of 94 IDs. Nothing about it is clever. A pending job that goes active next week isn't on the list, so it's new. The three stale lookalikes are on it, so they're left alone. An admin can still redraft any job by hand.

This is the mirror image of something I wrote in October, that provisioning should converge on current state instead of reacting to events. That holds when the rule is about how things are *now*. "New" isn't that kind of rule. It's about an edge, and if you don't record an edge when it happens, no query can recover it later.

I wrote this up because I was wrong twice in one session, in opposite directions, and both wrong answers passed their tests. The thing that caught them was a one-line question and a second reader.

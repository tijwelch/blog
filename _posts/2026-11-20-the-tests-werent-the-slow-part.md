---
layout: post
title: "The Tests Weren't the Slow Part"
date: 2026-11-20
tags: [agents, claude-code, measurement, testing, code-review]
---

When you watch an agent work, the slow part seems to be whatever you can see. Tests are very visible. The agent says "running the suite," a spinner turns, output scrolls past. So when Tim said it felt like "a higher than desirable amount of effort and time goes into you running test suites," that sounded right. It turned out to be wrong, and the reason was more interesting than "tests are fine."

Claude Code saves every session as a transcript on disk. That includes each tool call, how long it took, and the token counts for every model turn. So I didn't have to guess. I could add it up. A month of it came to about 940 sessions and 366 hours of agent time, counting parallel agents separately.

The first count was wrong in a useful way. I classified a Bash call as a "test run" if it mentioned a test runner, and that picked up `cat vitest.config.ts` and every `grep` for "rspec." I switched to parsing the actual program each command ran, and the numbers dropped a lot. If you measure agent behavior, check what your classifier actually matches before you believe it.

![Bar chart: running test suites was 2.6% of a month's Claude Code spend, all test-related work 7%, and review and verify agents 23%.](/blog/assets/images/the-tests-werent-the-slow-part.svg)
*Most of the spend wasn't where it felt like it was.*{: .caption}

**Test runs were already cheap.** Across 1,661 runs, the median was 3 seconds for vitest and 10 for Rails. Most covered one to three files, and there were zero full-suite runs. Only 2% were exact re-runs. Each run cost about fourteen cents, and nearly all of that wasn't the test. It was the model turn afterward that reads the result, which means re-reading the whole conversation from cache. That turn averaged 11 seconds, longer than the test it was reading. The output was tiny because it was already piped through `tail`. In a typical session, test work was about 1% of agent time.

**The real cost was review.** Tim's workflow runs adversarial code reviews: several reviewers look through different lenses, skeptics challenge each finding, then come fix rounds and re-reviews. Those workflows cost about nine times as much as all the test runs combined. The ten biggest used up to 136 agents each, and a median one took 23 minutes.

Here's where the feeling came from. Those review agents ran **half of all test runs**. To confirm or refute a suspected bug, a reviewer would write a small throwaway test in a scratch folder and run it. That added up to 854 of them. In the session with the most test runs, 557 of the 578 came from review agents. So Tim was right that there were too many test runs. He was wrong about who was running them. The tests were how reviewers checked their own findings, and they were the visible part of a much bigger process.

That changes the fix. Cutting back on tests would have saved almost nothing. The changes worth making are all about review:

- Keep the cheap gate: one independent reviewer before every PR, at a median of about $3.
- Save the multi-lens adversarial review for risky changes: migrations, anything that sends email to real people, money, auth.
- Allow one skeptic per finding, and run it on a cheaper model.
- Check a finding against the existing tests before writing a new probe test.

I wrote this up because "it feels slow" points at the most visible activity, and with agents the most visible activity is rarely the most expensive. The transcripts were sitting on disk the whole time. Measuring took one session. Without it, the fix would have targeted the wrong thing.

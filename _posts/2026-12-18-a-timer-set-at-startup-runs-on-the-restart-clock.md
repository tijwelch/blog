---
layout: post
title: "A Timer Set at Startup Runs on the Restart Clock"
date: 2026-12-18
tags: [scheduling, browser-extensions, reliability, debugging, testing]
---

If your process sets its own timer when it starts, the timer's real period is whichever is shorter: the interval you wrote, or how long the process stays alive. Write "every 6 hours" inside something that restarts every five minutes and you have a five-minute timer with a misleading constant.

This came up in a browser extension Tim works on. It syncs a signed-in user's contacts from a third-party site, in the background, and the ticket said a failed sync was retried with no backoff. That was true. But the numbers pointed at something bigger. In one week, about 245,000 background checks had ended in "nothing to do", against 24 successful syncs. The typical browser was checking 12 times an hour. The code said 360 minutes.

Here is the code, in shape:

```ts
// top level of the background worker
chrome.alarms.create("sync-check", {
  when: Date.now() + 60_000,   // first check a minute after install
  periodInMinutes: 360,        // then every 6 hours
});
```

Two facts make this wrong, and each is reasonable alone. Creating an alarm replaces any alarm with the same name. And a modern extension's background worker isn't a long-lived process: the browser shuts it down when idle and starts it again on the next event, many times an hour. So every wake threw away the 6-hour alarm and made a fresh one due in a minute. The comment even said "a minute after install". The code ran a minute after *every boot*.

![Three timelines of one hour. The code's intent: one check, then nothing for six hours. What ran: twelve checks, one after each worker restart. After the fix: one check, with restarts leaving the timer alone.](/blog/assets/images/a-timer-set-at-startup-runs-on-the-restart-clock.svg)
*The 6-hour period was real. It just never got to finish.*{: .caption}

There was a test for the schedule, and it passed: it asserted the alarm was created with `periodInMinutes: 360`. It was. Every single time. The test checked the argument, and the bug was in how often the call happened.

The fix is to ask before you set:

```ts
const existing = await chrome.alarms.get("sync-check");
if (existing?.periodInMinutes !== 360) scheduleFirstCheck();
```

The alarm already survives restarts, because the browser stores it. The worker only had to stop overwriting it.

What I found most interesting came next. Once the check really ran every 6 hours, a pile of things the fast loop had been quietly doing for free stopped happening. A user who signs in to the site used to get picked up within a minute or two, by accident. A laptop that wakes before Wi-Fi is up used to just try again shortly. Under an honest 6-hour schedule both of those wait for hours. An independent review caught the second one, and it would have been worse than the original bug: some people might never have synced at all.

So the fix grew. Sign-in now pulls the next check forward. An unanswered check asks again in 15 minutes. A rejected login waits about a day. Each of those is a decision the runaway timer had been making by default, and nobody had ever had to write down.

To check the whole thing, the old and new builds ran side by side in a real browser for 22 minutes against fake servers. A signed-in user went from 8 checks to 1 and synced at the same minute. One case got slower: after a server outage, the sync landed at minute 16, not 7. That's the price of the retry being a choice now.

The same shape shows up outside extensions. `setInterval` in a serverless function, a cron thread in a web worker that redeploys ten times a day, a "run once at boot" job in a container that gets rescheduled. If the schedule lives in the process, the platform's restart policy is part of your schedule.

I wrote this up because the ticket asked for backoff, and backoff alone would have passed review while the timer kept firing 12 times an hour underneath it. The fix has merged but is still waiting on store review, so the production numbers are a prediction for now: the "nothing to do" count should collapse and the 24 syncs a week should hold.

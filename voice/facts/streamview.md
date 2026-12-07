# dataGriff facts — streamview and EventBridge (learn.streamview)

> Reminder: these facts are the source of truth for first-person claims about streamview, EventCatalog and the EventBridge tap in any hungovercoders content. Never invent specifics not listed here.

## streamview-on-a-serverless-setup
- **Date / period:** Claude Code cloud session on 2026-12-05. Not an interview: this is the one message he sent asking for the tutorial and the post.
- **Fact (want, in his words):** *"My goal was to understand if I could use it on a serverless setup with event bridge"*.
- **Fact (EventCatalog):** The post is for *"promoting my love of event catalog tooling and now stream view from the same company"*. He has also published [Deploy Event Catalog on Azure Static Web Apps](https://hungovercoders.com/blog/2024-12-13-deploy-event-catalog-on-azure-static-web-apps) (2024-12-13), so "I deployed EventCatalog to Azure Static Web Apps in 2024" is on the record.
- **Fact (the ask):** *"Can we convert learn.streamview into a more hungovercoded branded tutorial. Then let's make a blog post on it"*.
- **Fact (contributing, later the same day):** Asked whether streamview could take an EventBridge adapter, he said: *"Wondering if should try to contribute"*, then asked for an issue to be drafted and for this to be *"part of conclusion for blog too and next steps"*. No issue has been opened. Do not say one has.
- **Fact (bus per domain, 2026-12-05 and 06):** He asked *"How does stream view handle multiple topics or buses while maintaining one view"*, then said: *"An implementation I've used is a bus per domain so id want to know if that's possible"*. After the run he asked for the post to carry it: *"they were things I wanted to know"*. So "I have used a bus per domain" is on the record. Where, when and how many buses are not.
- **Fact (the demo's events, 2026-12-07):** After the post went live he asked: *"Is the demo too similar to the classic orders and paid etc? Could we have beer bought, drank and spilled or something similar? The demo looks to similar to others otherwise"*. He then chose a night at the bar with five events: `BeerBought`, `CardDeclined`, `BeerPoured`, `BeerDrunk`, `BeerSpilled`, on a `taproom` bus, with `till`, `bar` and `tables` as the buses per domain. The order, payment and shipping demo is gone from the repo and the post.
- **Fact (first use):** not given. It is not known whether he has run the demo on his own machine.
- **Fact (honest moment, 2026-12-06):** the queue reservation in the verdict below is his honest moment. He said so: *"I thought I'd given honest feedback with queue etc"*. Nothing about a moment during the build is given.
- **Fact (verdict, 2026-12-06):** *"Id use it as is even though my preference would be for not have to deploy a queue. I happen to be using event bridge at the moment because it's low maintenance and cheap, so streamview having to deploy a queue is a small price!"* So "I'd use it as is", "I'd rather not deploy a queue" and "I am using EventBridge at the moment because it is low maintenance and cheap" are on the record. Where he uses EventBridge is not.
- **Fact (would do differently, 2026-12-06):** *"The queue preference covers what I'd do differently"*. So the post's queue line stands for this beat. Do not add a separate one.
- **Fact (day context, 2026-12-06):** *"I was at the mercy of a two night out hangover but my day was brightened up by the release of a new tool by event catalog"*. And then: *"The two days hangover was from a work Christmas do and a mates get together following day. At the Christmas do id been described as a cartoon drunk and a light bulb thief over slack. Luckily that was the worst of the missing memories that were filled in."* No names, no employer and no further detail of either night are given: add none.
- **Fact (who did what):** Claude Code wrote the scripts, the tutorial and the post, and ran everything in its own sandbox against AWS Emulator 1.0.1046 with streamview 0.1.12. The captures in the post and the repo are from that run: 40 orders for the recording, and a later batch for the still of the drifted Clwb Tropica order (`total` of `"114.00"`, a trace of 3 events over 3.0 s). The first version of the repo was also made by Claude Code, in an earlier session the same day.
- **Captures since 2026-12-07 (these replace the earlier numbers below wherever the two differ):** all re-shot with the bar events on AWS Emulator 1.0.1046 and streamview 0.1.12.
  - Recording `bar-night-live`: 40 rounds, 110 events received and stored, 0 rejected, over 1 minute 43 seconds. 35 bought, 35 poured, 33 drunk, 2 spilled, 5 cards declined.
  - `drift-and-trace.png`: round 36, one pint of Fubar, `price` of `"6.90"`, a trace of 3 events over 2.0 s.
  - `three-buses-one-trace.png`: 12 rounds on `till`, `bar` and `tables`, 34 received and stored, 0 rejected. The panel reads "EventBridge bus · till" and the trace is 3 events over 2.0 s.
  - Lazy tap: 6 envelopes, 6 accepted, 0 rejected, traced by `detail.roundId`.
  - `CardDeclined` is red from its name. `BeerSpilled` is not: streamview picks red from words such as failed, declined and error.
- **What the run showed (tool facts, safe to state impersonally):**
  - streamview's own limits page says there are no adapters for SNS, SQS or EventBridge, and that it shows their icons for that `broker` value.
  - The tap (catch-all rule, a queue of its own, `tap.sh`, `streamview serve -`) works end to end on the emulator.
  - The catch-all pattern `{"source":[{"prefix":""}]}` delivers on emulator 1.0.1046: 6 of 6 events. The first README said empty-prefix patterns never deliver; that was not reproduced and was removed.
  - Raw EventBridge envelopes work with no mapping (`--correlation-field detail.orderId --icon eventbridge`): 6 accepted, 0 rejected, lanes named in lower case. The drift check then sees only the envelope's top level, so a change inside `detail` is not flagged.
  - Envelope `time` has no fraction of a second on the emulator, so trace steps are whole seconds.
  - The prototype adapter (`adapters/eventbridge`, Node.js) read three buses (orders, payments, shipping) into one streamview on the emulator: each bus its own `channel`, one order traced across all three with millisecond times. Run twice: 8 orders (24 received, 24 stored, 0 rejected) on 2026-12-05, and 12 orders (36, 36, 0) on 2026-12-06 for the capture `three-buses-one-trace.png`, where the panel reads "EventBridge bus · orders" and the trace is 3 events over 2.1 s. One account and one Region only.
  - Nothing was run against a real AWS account, and the Docker route for the emulator (macOS and Windows) was not run in the sandbox.
- **Never claim:**
  - That he ran the demo, saw the page, clicked an event or hit a problem. Nothing says he did.
  - Any feeling about streamview beyond the stated love of the EventCatalog tooling.
  - A verdict beyond the one he gave on 2026-12-06 ("I'd use this in production", "I'll be reaching for this").
  - That it works on real AWS. Not tried.
  - How long he has used EventCatalog, or where, beyond the 2024 post.
- **Allowed framings:** (verbatim from the session)
  - *"my love of event catalog tooling"*
  - *"stream view from the same company"*
  - *"understand if I could use it on a serverless setup with event bridge"*
- **Permissions:** use anywhere within streamview and EventCatalog content.
- **Source:** Claude Code session, 2026-12-05 (his message).

# Benchmark reports and investigations

These are dated records of particular code, prompts, model configurations and benchmark policies. Their results and evidence are historical, not instructions for running today's checkout. Words such as "current", "latest" and "next" inside an old report refer to that report's snapshot.

## Latest report

[Combined Illustrator, TB3.1–TB3.4 and TB4 results](https://stanz.cc/acu/reports/latest/) covers the 19–20 November 2026 round of [issue #52](https://github.com/stanley50z/ahk-computer-use/issues/52): GPT-6.2 Astra on the Pi arms and Fable 5.2 on the Claude Code arms (75 trials, original final-output comparisons, side-by-side video playback, and a task-by-task comparison with the 5 November round). Its TB4 tab has ACU on Cua Driver Bench, 20 November 2026, on Fable 5.2 (low effort) and Sonnet 5.5 (medium effort), 90 trials each, beside the 12 November run and the other drivers' published runs. The [5 November](https://stanz.cc/acu/reports/2026-11-05/) and [20–21 October](https://stanz.cc/acu/reports/2026-10-22/) reports remain at their dated addresses. The public copy uses silent videos up to 720p; full-resolution clips and audio remain local.

The stable `reports/latest/` link points to the newest published report. The public copy is a reviewed static bundle, not this repository's `main` checkout. nginx on the `aws-dev` EC2 host serves it from `/var/www/acu/` at https://stanz.cc/acu/. That folder sits outside the stanz.cc home page's web root, so the home page deploy leaves it alone. To publish a round, copy its bundle to `/var/www/acu/reports/<date>/` and point `/var/www/acu/reports/latest/index.html` at it; [stanley50z/stanz-cc-website](https://github.com/stanley50z/stanz-cc-website) documents the nginx side. Local paths, raw sessions, logs and work documents are excluded from the public bundle.

Until 1 December 2026 the bundle was served by GitHub Pages from the `gh-pages` branch, whose history still holds every report published through the 19–20 November round. That branch now holds only a redirect, which sends old `stanley50z.github.io/ahk-computer-use/...` links to the same path under https://stanz.cc/acu/.

## Current instructions

- [ACU installation, usage and debugging](../../README.md)
- [Benchmark scenarios, profiles, measurement and cleanup](../../bench/README.md)
- [Current Illustrator actor task](../../bench/scenarios/illustrator-pen-tool.md)
- [Domain terms](../../CONTEXT.md) and [architectural decisions](../adr/)
- [Project agent instructions and desktop approval](../../AGENTS.md)

Current Illustrator actors draw and leave the document open; maintainers export it unchanged. Current rounds use three scheduled trials per selected configuration and retain every reviewed success in averages, without token-based trimming. Old actor-export, single-attempt, five-trial or trimming specifications below remain evidence of earlier policies, not active requirements. ACU leaves desktop state in place; old restoration/keep-foreground/takeover and per-run-approval descriptions are superseded by the current instructions.

## Reports to start with

- [TB4: ACU on Cua Driver Bench, 2026-11-12](cua-driver-bench-acu-2026-11-11.html): all ten Windows tasks of Cua Driver Bench v2, 90 trials, next to the other drivers' published runs. The file name keeps the date of the first run.
- [Illustrator v0.11 round, 2026-10-20](illustrator-pen-export-v011-round-2026-10-20.html): all 15 scheduled slots, reviewed outcomes and comparison images.
- [Illustrator input/runtime audit, 2026-10-20](illustrator-shift-c-and-runtime-audit-2026-10-20.html) and [three-failure investigation](illustrator-three-failures-investigation-2026-10-20.html).
- [GUI-360 feasibility](gui-360-feasibility.html): source inspection and limitations behind the TB3 Office scenarios, not a current TB3 results report.
- [Historical four-trial turn-by-turn report](testbench-2-four-trials-turn-by-turn-2026-10-11.html): curated command/output evidence for the earlier four-configuration, actor-export task. Its timings and policies are not today's ranking or execution rules.
- [Original ACU progress snapshot](acu-progress-2026-10-08.html): implementation history before the current CLI and desktop-state policy.

Other dated files in this directory remain available as historical records. File names using Testbench 1/TB2 refer to Calculator/Adobe Illustrator Pen Tool (formerly Pen and Export); current CLI identifiers are in the benchmark guide.

## Public and local evidence

Raw native agent session archives stay local. Curated historical reports, including the turn-by-turn report, may retain selected commands, tool outputs, assistant task messages and comparison images. This is not a requirement to publish every trial's output collection.

Paths under `.pi/`, absolute `C:/...` paths, `file:///` links and local recording paths refer to private/local artifacts and may be unavailable in another checkout. They are provenance pointers, not promised public downloads. Do not bulk-publish raw sessions or logs to make those links work. Original results and evidence are not silently rewritten to match newer policies.

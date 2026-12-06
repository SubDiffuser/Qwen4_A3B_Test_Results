# Qwen4_A3B_Test_Results Dual & Singel Blackwell GPU Test Data

I was in the middle of a big batch of Single/Dual GPU tests to work out the best out of box performance for Qwen3.8 Flash Next when Qwen4 dropped - so I ran some test using LLMBenchmark across the best 4 Blackwell cards in Single and Dual GPU mode.

Tests are not gospel - no optimizations were carried out - but results are interesting, so putting them here incase they are of any value to anyone planning on building Qwen4 A3B homelab system.

I [a human] did the data runs/card swaps
AI [Hermes/Qwen3.8FN] did the data analysis/documentation

When the Flash Next results are done, I'll publish those too, theres alot more in there to chew over.

Essentially the results show 5060Ti is a great card for Qwen4, and throwing more money at the GPU side of the system doesn't bring you a correlated result

Test Rig was a Threadripper 3970x w/ 128GB Ram @3600mhz so the model was either all in VRAM or split into DRAM, running Arch Linux

When a dual GPU test was run, the helper GPU was also delivering the video output, where a single GPU was tested, it was not delivering any video output and all memory was free for the LLM.

**In short:** across all three test formats, the 5060 Ti is the value king at 31.6 tok/s per £100, while every dual-GPU pairing loses on decode to a single card costing less than half as much: the best dual (5080+5060Ti) lands +4% on the scenario battery against a lone 5060 Ti at 3.7× its price. The 5090 is the outright fastest (400 tok/s decode, 49.8 s battery) but its step from the 5080 costs +185.7% more money for +19.3% more speed, which is exactly the uncorrelated spend the headline warns about. The full breakdown, charts, cost ladders and the Qwen 4 vs Qwen 3.8 answer-quality scoring live in the [analysis index](index.html).

## Headline numbers (solo cards)

| Rig | Price | Decode (tg32, c1) | Four-scenario battery | tok/s per £100 |
|---|---|---|---|---|
| 5060 Ti | £650 | 185 tok/s | 117.5 s | 31.6 |
| 5070 Ti | £1,250 | 260 tok/s | 73.5 s | 27.4 |
| 5080 | £1,750 | 320 tok/s | 59.4 s | 21.7 |
| 5090 | £5,000 | 400 tok/s | 49.8 s | 11.0 |

Dual-rig results live on the Test suite and Scenarios pages. Short version: no pairing beat its solo equivalent, and the cheapest solo card out-thinks configurations costing several times more.

## The pages

- [Executive summary](index.html) — round-up, money ladder, buy table, answer-quality verdict
- [Single request](single_request.html) — one prompt through every rig; directional, not decisive
- [Test suite](test_suite.html) — LLMBenchmarks scripted suite: decode, first token, concurrency 2, value per pound
- [Scenarios](scenarios.html) — the agent / code / role-play / research battery end to end
- [Response quality](response_quality.html) — Qwen 4 vs Qwen 3.8 writing the same red-team brief

## Numbers behind the headline

- **GPU prices as supplied:** 5060 Ti £650 · 5070 Ti £1,250 · 5080 £1,750 · 5090 £5,000; a dual costs the sum of its two cards.
- **Answer quality:** 17 saved generations of one shared prompt (Qwen 3.8 as Flash Next NVFP4, Basalt's own build; Qwen 4 as the Uncensored Basalt model from Shockem), scored against a 25-element rubric. Qwen 3.8 wins 86.7 to 69.2 — on format compliance, since coverage of the brief was a near-tie.
- Every figure is computed from the raw result files at build time; charts are inline SVG, no JavaScript.
- Every page ends with an assumptions and data-issues footnote: the rig pairing Basalt refused, the token count that looks ten times out, and the cold-cache oddities are named rather than smoothed over.

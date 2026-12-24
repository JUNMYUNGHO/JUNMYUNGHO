# Myungho Jun · 전명호

I work at [Kukje Engineering](https://www.kjlab.co.kr/) in Korea, where I built our equipment website with AI coding tools. I also run [Miracle AI](https://www.miracleaivision.com/). I build tools that help people check an important detail before acting on it.

[Try an oven inquiry](https://junmyungho.github.io/inquiry-to-drawing/#volume) · [Read a notice with OmniSight](https://www.miracleaivision.com/?lang=en#demo)

## What should a drawing leave blank?

A customer writes “경첩은 왼쪽으로 할지 고민 중입니다.” They're considering a left hinge. Should the drawing show holes on the left?

I built [inquiry-to-drawing](https://github.com/JUNMYUNGHO/inquiry-to-drawing) with AI coding agents to explore decisions like this. It's a personal prototype for turning Korean and English drying oven requests into draft specifications and review drawings. All examples are synthetic.

[Try the demo](https://junmyungho.github.io/inquiry-to-drawing/) · [Explore the hinge question](https://junmyungho.github.io/inquiry-to-drawing/hinge-review/) · [Inspect the results](https://github.com/JUNMYUNGHO/inquiry-to-drawing/blob/main/evals/results/compare.md)

[Grok 4.7 API evaluation](https://github.com/JUNMYUNGHO/inquiry-to-drawing/blob/main/grok-evaluation.md) · I ran both readers on the same 94 synthetic inquiries. On 30 held-out cases, the offline rules matched 23 and the Grok workflow matched 30. Both matched the 64 development cases. In one case the customer corrected the width and depth. The rules kept the original numbers. Grok swapped them and preserved the height. I wrote the examples with AI assistance, so I'd like to repeat this with independently written cases.

## What time, and which room?

I built [OmniSight](https://github.com/JUNMYUNGHO/omnisight) to help people read everyday notices in Korean and English. Try the Meeting example and run OCR. The browser reads the image locally, picks out the time and room, and lets you correct the text before listening. The glasses view simulates a display. I still need to test it on hardware.

[한국어 데모](https://www.miracleaivision.com/#demo) · [English demo](https://www.miracleaivision.com/?lang=en#demo) · [Reader tests](https://github.com/JUNMYUNGHO/omnisight/blob/main/reader.test.mjs)

[Six-image Grok 4.7 experiment](https://github.com/JUNMYUNGHO/omnisight/blob/main/vision-experiment.md) · In a separate API test, five of six synthetic signs matched in full. The English menu had a transcription mismatch. All ten absent date, time and room fields stayed blank. I still need to test everyday photos with blur and glare.

## What I want to build next with Grok

I'd use Grok Build to turn failures into regression tests and Grok Bot to draft questions for my review when an order is ambiguous. With Ultra, I'd use Grok to write Korean and English FAQs from approved specifications. I'll share failures with the input, expected result, observed result and model version.

[X · @johnccamino](https://x.com/johnccamino)

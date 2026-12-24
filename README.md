# Myungho Jun · 전명호

I work at [Kukje Engineering](https://www.kjlab.co.kr/) in Korea, where I built our equipment website with AI coding tools. I also run [Miracle AI](https://www.miracleaivision.com/). I build tools that help people check an important detail before acting on it.

[Try an oven inquiry](https://junmyungho.github.io/inquiry-to-drawing/#volume) · [Read a notice with OmniSight](https://www.miracleaivision.com/?lang=en#demo)

## What should a drawing leave blank?

A customer writes “경첩은 왼쪽으로 할지 고민 중입니다.” They're considering a left hinge. Should the drawing show holes on the left?

I built [inquiry-to-drawing](https://github.com/JUNMYUNGHO/inquiry-to-drawing) with AI coding agents to explore decisions like this. It's a personal prototype for turning Korean and English drying oven requests into draft specifications and review drawings. All examples are synthetic.

[Try the demo](https://junmyungho.github.io/inquiry-to-drawing/) · [Explore the hinge question](https://junmyungho.github.io/inquiry-to-drawing/hinge-review/) · [Inspect the results](https://github.com/JUNMYUNGHO/inquiry-to-drawing/blob/main/evals/results/compare.md)

The offline rules passed 23 of 30 held-out cases. In one failure, the customer explicitly said the hinge was on the left when viewed from the front. The reader recorded the right side. I want to see whether a model can reduce these errors without turning tentative requests into firm decisions.

## What time, and which room?

I built [OmniSight](https://github.com/JUNMYUNGHO/omnisight) to help people read everyday notices in Korean and English. Try the Meeting example and run OCR. The browser reads the image locally, picks out the time and room, and lets you correct the text before listening. The glasses view simulates a display. I still need to test it on hardware.

[한국어 데모](https://www.miracleaivision.com/#demo) · [English demo](https://www.miracleaivision.com/?lang=en#demo) · [Reader tests](https://github.com/JUNMYUNGHO/omnisight/blob/main/reader.test.mjs)

## What I want to test with Grok

I plan to compare the Grok API with the offline rules on 64 development and 30 held-out synthetic inquiries. I haven't run a live Grok evaluation yet. I'd use Grok Build to turn new failures into regression tests, Grok Bot to draft follow-up questions for my review, and Grok through Ultra to write Korean and English FAQs from approved specifications. I'll share reproducible failures with the input, expected result, actual result and model version.

[X · @johnccamino](https://x.com/johnccamino)

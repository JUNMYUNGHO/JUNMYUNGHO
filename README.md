# Myungho Jun · 전명호

I work at [Kukje Engineering](https://kjlab.co.kr/) in Korea. I built our equipment website with AI coding tools and am working on the next version. At [Miracle AI](https://www.miracleaivision.com/), I'm exploring how smart glasses could help people read everyday notices in Korean. OmniSight is at an early stage.

## What should a drawing leave blank?

A customer writes “경첩은 왼쪽으로 할지 고민 중입니다.” They're considering a left hinge. Should the drawing show holes on the left?

I built [inquiry-to-drawing](https://github.com/JUNMYUNGHO/inquiry-to-drawing) with AI coding agents to explore decisions like this. It's a personal prototype for turning Korean and English drying oven requests into draft specifications and review drawings. All examples are synthetic.

[Try the demo](https://junmyungho.github.io/inquiry-to-drawing/) · [Explore the hinge question](https://junmyungho.github.io/inquiry-to-drawing/hinge-review/) · [Inspect the results](https://github.com/JUNMYUNGHO/inquiry-to-drawing/blob/main/evals/results/compare.md)

The offline rules passed 23 of 30 held-out cases. In one failure, the customer explicitly said the hinge was on the left when viewed from the front. The reader recorded the right side. I want to see whether a model can reduce these errors without turning tentative requests into firm decisions.

## Next experiment

I plan to compare the Grok API with the offline rules on the same 94 synthetic inquiries. I haven't run a live Grok evaluation yet. I'd use Grok Build to turn new failures into regression tests, Grok Bot to draft follow-up questions for my review, and Grok through Ultra to write Korean and English FAQs from approved specifications. I'll share reproducible failures with the input, expected result, actual result and model version.

[X · @johnccamino](https://x.com/johnccamino)

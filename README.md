# LLM inference, visualized

An interactive walkthrough of how a large language model serves a request: tokens, prefill and decode, the KV cache, continuous batching, speculative decoding and serving at scale. 29 chapters, each one animated.

**Open it: https://ashwani65.github.io/llm-inference-visualized/inference/**

## How to read it
- The first chapter is a map. Click any label to jump to its chapter.
- Arrow keys step through a chapter. Space plays it.
- The last chapter is an atlas of every concept, with search.

## How it was made
I built this with coding agents while studying LLM inference after my M.Tech thesis. Each chapter lists its sources: the papers, the vLLM documentation (checked against vLLM 0.35.0 in December 2026) and the official model cards.

The simulators are models, not benchmarks. Their hardware settings come from published specifications, cited in the chapter. One setting is still assumed: the step-time model runs the GPU at 40% of its peak compute. It will be replaced by a measurement.

## Found a mistake?
Open an issue, or write to ashwani.11803318@gmail.com.

By [Ashwani Singh](https://ashwani65.github.io/).

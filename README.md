# Sushant Sakhalkar

[Research homepage](https://sushileo7.github.io/) · [Technical notes](https://sushileo7.github.io/#notes) · [About me](https://sushileo7.github.io/#about)

I write about distributed inference, KV cache transfer and the measurements that explain why an LLM response feels fast or slow.

## Disaggregated inference

[**Part 1 · One model, two jobs**](https://sushileo7.github.io/disaggregated-inference/part-1/)  
December 30, 2026 · 9 min read

Why does an answer sometimes pause after the first token? Follow a prompt through prefill and decode, then [try the handoff calculator](https://sushileo7.github.io/disaggregated-inference/part-1/#calculator) to see how much time it takes to move the KV cache.

[![Prefill passes the KV cache to decode](disaggregated-inference/part-1/preview.png)](https://sushileo7.github.io/disaggregated-inference/part-1/)

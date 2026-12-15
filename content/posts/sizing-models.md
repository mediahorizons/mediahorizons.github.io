+++
date = '2026-12-15'
draft = false
title = 'All the models fit to run'
tags = ["local models","work in public"]
description = "Finding a model that works for your hardware is more complex than I thought. Here's some back-of-the-napkin math."
summary = 'The limitations of local models depend on your hardware. But which numbers matter?'
+++

There's a basic question we have to grapple with before experimenting with local models: **Which ones can our computers actually run?**

We have, as it turns out, a lot of choices.

[Hugging Face](https://huggingface.co/models), an online repository of [open-weight models](https://hai.stanford.edu/ai-definitions/what-is-an-open-weight-model), lists more than 3 million of them in its database. Some require over 1 TB of storage on your hard drive, and slightly more memory than that to actually return a single response.

But most of us won't be running models that large on our laptops or newsroom desktops ([small, slow and stupid]({{< relref "small-slow-stupid" >}}), remember?). So we need to dial in our size limitations based on our hardware.

Sure, there are online calculators for the task --- [willitrunai.com](https://willitrunai.com/), [canirun.ai](https://canirun.ai/), [runthisllm.com](https://runthisllm.com/) and [runailocal.dev](https://runailocal.dev/), to name a (similar) few. Software for running local AI, like [LM Studio](https://lmstudio.ai/download), also provides estimates on whether a given model will fit on your machine. Those tools might be all you need if you're looking for a quick reference.

But I was after some back-of-the-napkin math and a better grasp of which variables matter, especially as new models drop. And because one of our central tenets here at the Media Horizons Lab is [working in public]({{< relref "building-a-lab" >}}), I'm going to take a crack at an explanation in an attempt to test my own understanding.

If I'm off base here, [please yell at me online](https://bsky.app/profile/mtdukes.bsky.social).

Otherwise, let's start with a simplified formula that at least makes sense to me:

Memory required = Model size × Precision + Context + Overhead
{.formula}

Here's how that breaks down.

Model size
: The training phase of a model's development produces some number of **parameters**, the internal weights and biases that turn a prompt into a response. Modern models have billions or trillions of parameters, and the model name will typically note the approximate model size (*e.g., 12B, 70B*). Generally, more parameters mean a more capable model.

Precision
: This is a measure of how much the full model has been compressed. Precision is indicated by the number of **quantization bits** used to store each parameter (divided by 8 to convert bits to bytes). Model names sometimes note this with a "Q" or "bit" (*e.g., Q8/8bit uses about 1 byte per parameter, Q4/4bit uses about half a byte per parameter*). Smaller numbers mean less precision and a smaller model. 

Context
: When models are loaded from long-term storage (your hard drive) to short-term memory (your available RAM), you'll also need extra short-term memory for the model's **context window**. This includes the model's reasoning, its responses and the information you've provided, like your own prompts and uploaded files.

Overhead
: Your computer runs basic software, like the operating system, even when all other programs are shut down. At least some of your machine's memory will be tied up with **overhead** and unavailable to a local model.

For the sake of illustration, let's look at a version of [Gemma 4 12B](https://huggingface.co/lmstudio-community/gemma-4-12B-it-QAT-GGUF), one of Google's latest open-weight offerings. It has 11.9 billion parameters. Some of those parameters use different levels of precision, but Claude's review of the model's metadata suggests 4.7 quantization bits is about average. 

11.9B parameters × 4.7 bits/8 bits per byte = ~7 GB memory to load
{.formula}

Next, add in about 20% extra for context. 

I'm typing this on my University of Florida-owned laptop, a MacBook Pro with 24 GB of memory. So I'll add maybe *another* 30% of that total memory for overhead, and that will give me something like this.

~7 GB memory to load + 1.5 GB memory for context + ~7 GB memory for overhead = 15.5 GB memory required
{.formula}

In addition to my MacBook Pro, I also have a cheaper MacBook Neo with 8 GB of memory I bought for personal use over the summer. Both of these devices *can* run local models, but available memory puts a limit on which ones.

Gemma, which needs a [minimum of 7 GB](https://lmstudio.ai/models/google/gemma-4-12b-qat) of memory, and OpenAI's GPT-OSS 20B, which needs [a minimum of 12 GB](https://lmstudio.ai/models/openai/gpt-oss-20b), each fit on the MacBook Pro with a 20% margin for context and more for my overhead.

But Gemma fails on the Neo. 

With 8 GB of total memory, a 7 GB model leaves about 1 GB for context and overhead, which isn't nearly enough.

An even smaller model in the same family, [Gemma 4 E4B](https://lmstudio.ai/models/google/gemma-4-e4b), does load and respond.

But slowly. 

It took almost 5 minutes to answer a short query: "What is journalism good for?" Different models on the MacBook Pro, by comparison, generated text about 6 to 14 times faster.

{{< collapse summary="**Full results: MacBook Neo vs. Pro**" >}}
| Measure | Neo/Gemma 4 E4B | Pro/Gemma 4 12B | Pro/GPT-OSS 20B, medium reasoning | 
|---|---|---|---|
| Generation speed (avg.) | 5.42 tok/s | 33.46 tok/s | 77.98 tok/s |
| Total tokens generated (including reasoning) | 1,527 | 1,542 | 1,172 |
| Response length | 628 words | 609 words | 527 words |
| Time to first token | 2.33 s | 0.14 s | 1.15 s |
| Reasoning time | 2 min 36 s | 19.94 s | 3.28 s |
| Total time, including reasoning (est.) | ~4 min 45 s | ~46 s | ~16 s |

*Source: LM Studio*
{{< /collapse >}}

We'll talk more about the speed issue later. And we're also not comparing response quality yet.

But with just these few data points, I'm starting to get a sense of how we can evaluate models across different hardware, especially if we upgrade to a beefier system, [like a ~$5,000 Mac Studio](https://runailocal.dev/mac/mac-studio/).

We're looking for a sweet spot between hardware cost and model capability --- judged by how models handle actual journalism tasks. Not by vibes, abstract benchmarks or how well they book reservations.

Maybe you've already found that sweet spot for your own use cases. If so, I'd love to hear about it. Reach out at [mt.dukes@ufl.edu](mailto:mt.dukes@ufl.edu), or send me a note on [Bluesky](https://bsky.app/profile/mtdukes.bsky.social) or [LinkedIn](https://www.linkedin.com/in/tylerdukes/).
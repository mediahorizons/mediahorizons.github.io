+++
date = '2026-12-11'
draft = false
title = "How (maybe) to avoid the tech dependency trap"
tags = ["local models"]
description = "Local models are a promising option for tackling common journalism tasks without giving away our agency. That's my theory, anyway."
summary = 'AI companies hate this one weird trick.'
+++

Among the many lingering discomforts I have with journalism's AI-infused future, **dependency** ranks pretty high on the list.

The past quarter-century is packed with cautionary tales about our over-reliance on the offerings of powerful tech giants. [Facebook's dubious claims](https://www.niemanlab.org/2018/10/did-facebooks-faulty-data-push-news-publishers-to-make-terrible-decisions-on-video/) prompted disastrous business strategies. Google's stranglehold on search means publishers of all sizes [must play by the company's rules](https://www.theverge.com/c/23998379/google-search-seo-algorithm-webpage-optimization) or face invisibility online.

We already know Facebook and Google aren't our friends. OpenAI and Anthropic aren't either.

So as more and more newsrooms look to "embrace AI" in one form or another, how do we avoid walking right into the same dependency trap? How do we ensure our critical newsgathering processes, when and if they do use generative AI, aren't at the mercy of companies that **are not and will never be** aligned with our journalistic mission?

One potential solution we'll explore here at the lab is the use of **local models**. 

Instead of operating remotely in a data center controlled by an AI company, local models are tiny enough to run on a laptop. They're slower and much less capable than some of the frontier models that are, for example, [reverse engineering Grand Theft Auto VI](https://www.bbc.com/news/articles/c64gn8pe5eeqo) or [exposing hidden weaknesses in cryptography](https://www.nytimes.com/2026/12/07/us/politics/nsa-encryption-ai.html).

But small, slow and stupid *might* be good enough.

For a lot of thorny journalism tasks (audio/video transcription, data extraction), all we really need is a halfway decent local model capable of narrow, well-defined jobs.

Let's say, for example, you want to determine which parts of an upcoming local government meeting are potentially newsworthy. Most reporters can do this pretty quickly, scanning an agenda to see if one or more items might be worth their time. But what if you're a local reporter covering five counties, each with several municipalities, a few school boards and, heaven help you, [a special district](https://www.youtube.com/watch?v=3saU5racsGE) or two?

To help decide where to focus your efforts, you can ask a model to judge whether a given agenda item is newsworthy, based on a simple prompt you write in plain English. You can ask that model to make those judgments one at a time, over and over again --- breaking a big task (lots of long agendas) down into many discrete tasks (hundreds of agenda items) --- and alert you when something meets your own newsworthiness criteria.

The core LLM component here is a [classic classification task](https://www.ire.org/2026/08/13/using-llms-in-data-journalism-can-be-trustworthy-if-these-five-elements-are-in-your-methodology/). It's tiny, specific and [error-resilient](https://newsproduct.org/blog/unlocking-audience-insights-lean-strategies-and-ai-tips-for-news-professionals), because we can quickly evaluate false positives and throw out bad suggestions.

We don't need a complex language model for that. We don't need to pay OpenAI or Anthropic for tokens, or waste GPU calculations in a Northern Virginia data center.

We can do this kind of classification on an off-the-shelf machine in our newsroom. [That we control](https://futurism.com/artificial-intelligence/sam-altman-hates-local-ai-models-computers).

Testing how effective these models can be --- [especially as they improve](https://www.wired.com/story/ai-has-so-many-problems-local-ai-might-solve-them-all/) --- is one of the things we'll be working on.

I am by no means a pioneer here. [Dhrumil Mehta](https://dhrumilmehta.com/), at the Tow Center at Columbia University, and [Aarushi Sahejpal](https://www.aarushisahejpal.com/), at American University and the [Investigative Reporting Workshop](https://investigativereportingworkshop.org/), led [a session on this very topic](https://schedules.ire.org/nicar-2026/#/session/1226) nearly a year ago at the 2026 Computer-Assisted Reporting Conference. [Their walkthrough](https://github.com/aarushisahejpal/localmodels-nicar26), complete with sample code, is still available. I haven't stopped thinking about it since.

I imagine a lot of you reading this have done some experimentation in the local model space too. So I'd love to hear from you, especially as I wrap my head around what sort of testing, evaluation and documentation needs to happen before these models and tools are actually useful to local newsrooms.

Reach out to me at [mt.dukes@ufl.edu](mailto:mt.dukes@ufl.edu) or on Bluesky at [@mtdukes.bsky.social](https://bsky.app/profile/mtdukes.bsky.social). Share what you're working on and what you've learned, and I'll be happy to do the same.

And stay tuned as I document the lab's progress here.
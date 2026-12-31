+++
authors = ["Yadullah Duman"]
title = "2026 was about adopting AI. 2027 is about owning it."
date = "2026-12-31"
description = "What I learned helping teams adopt AI in 2026, and why I’m betting on local AI in 2027."
categories = ["Agentic Coding"]
tags = ["Agentic Coding", "AI", "Local AI"]
+++

2026 was a wild year for me. It felt like a very long year too. Career-wise, I made a great decision to focus on how to execute agentic engineering properly at scale. I learned a lot. I created a training course[^1] together with my friends [Tobi](https://www.linkedin.com/in/tobi-w/) and [Claas](https://www.linkedin.com/in/claas-busemann-11a4879/). I met new and exciting clients. I gave my first talk on stage. And lastly, I moved to Munich!

I am very grateful for this year and thanks to all of you who I had the pleasure of working and nerding out with in these fascinating times!

With this year ending, I want to look back and look forward and share my thoughts with you.

Around the end of 2025, it was crystal clear to me that 2026 would be all about AI adoption. It happened. It kept me busy helping lots of clients with their adoption strategies and now looking back I can say that AI coding tools have advanced quite a lot (more than I expected). There is no barrier to entry. Everyone can just start building stuff (see xQc[^2]). The differentiator between good and bad agentic engineering is still quality. It's still all about verification and comprehension of your system. Maybe even more so now that people are naturally reaching swarms and factories.

For those who are still anti-AI[^3], I can only say that you're playing with your employment status. I get the arguments, but the cat has been out of the bag for a while now. Just like with open-source software, it's up to us as users to get involved and shape this field. Look at software like Pi, OpenCode, LibreChat, Handy, ComfyUI, llama.cpp and many more great examples. All of these tools share a pattern. It's a movement towards AI independence. Software built around the idea that users should control their tooling, data, models and infrastructure rather than being at the mercy of a handful of AI labs.

I don't want to go deep into the AI labs, but I just want to say that there are lots of these great alternatives out there worth looking into. The space started with OpenAI, Anthropic and the like, but I feel like people are stuck with those providers and can't look elsewhere. It should be your responsibility as a tech lead to establish a way of working that is free of vendor lock-in. 

Vendor lock-in is dangerous and I've seen firsthand how painful it can be for my clients. Software teams committing their whole setup to Claude Code and then needing to refactor everything to make it agent-agnostic afterwards because management cancelled further subs due to high cost. Not being able to continue working productively because you've exceeded your usage quota. Not being able to just simply do your work because the model flagged your query as dangerous. LLM research outright sabotaged in the results. And many more...

What is the solution to all of this? Local AI.

Let me elaborate a bit on what I mean by local AI. For me, it starts with downloading the weights of a model and running it on my machine and goes all the way up to running your own datacenter. And yes, renting a bunch of GPUs and running the models yourself counts as well. It's all about AI independence. Building a stack that you own and control.

The funny thing is, once you start nerding around with local AI, you pretty much force yourself to build a model-agnostic setup. You try out a model, two weeks later a better one comes out. You can just switch the model. Your setup still works. What I like even more about owning the stack is that if a model works really well for me, I can just keep using it. Who is going to deprecate it?

You also have pretty much unlimited tokens. Obviously, you are paying for the hardware and electricity or the GPUs you rented. But if I run the same eval against 5 different models on my machine over the weekend, I might wake up on Monday morning and the damn thing is still running. What I won't see is a message telling me that I have to wait until Thursday to continue working.

Why would I need a frontier model to transcribe a meeting? There are really good models out there specifically trained for that. And if you have a very specific use case yourself, you can fine-tune an existing model on your own data or even train your own. You can run uncensored models. You can do proper LLM research. The list goes on.

When I was prepping an internal talk at MaibornWolff about what happened in the AI space in 2026, I realized that most of the interesting stuff actually happened in the local AI space. I had surprisingly little to say about the frontier labs. The hardware is catching up and the open-weight models have gotten really damn good.

And slowly but surely companies are realizing this as well.

- Bending Spoons runs self-hosted open-weight models for most tasks and still uses closed-weight models for the more complex stuff and to review the work of the other models. They roughly halved their inference cost per PR since the beginning of 2026. Compared to their peak mid-year it went down by more than 90%.[^4]
- Revolut is serving 2000 engineers with a self-hosted GLM model on 56 GPUs. According to David Abitbol, who leads AI operations at Revolut, their bill for coding is now a tenth of what they used to pay Anthropic and OpenAI.[^5]
- What happens when you ask Shopify's AI assistant "Which products are almost out of stock?" A frontier model talks to you, but the one actually figuring out which GraphQL query to run is an open-weight model they trained specifically for that task. It scored slightly better than the frontier model on their eval, was 7 times faster and cost about 90% less to run.[^6]
- Airbnb fine-tuned a model to check for violations of their pricing and payment transparency policy. In their benchmark it matched the quality of frontier models at roughly 1% of the serving cost at their traffic volume.[^7]

Does that mean you should go ahead and buy dozens of GPUs? Probably not. If you send a handful of requests per day you are way better off just paying for the API. In the end, it's all about owning your stack and deciding what to route where.

So what's my bet for 2027? It will be the year of local AI. And I'm looking forward to it!

[^1]: btw probably the first agentic engineering training of its kind in Germany at that time!
[^2]: https://decrypt.co/385215/xqc-rage-coding-ai-prompt-engineering-officially-dead
[^3]: Salvatore Sanfilippo (antirez): [Don't fall into the anti-AI hype](https://antirez.com/news/158)
[^4]: Bending Spoons, [Q3 2026 Results, page 4](https://bendingspoons.com/documents/financials/2026/bsp_ex99-1-20261119-210314.pdf#page=4): "[...] reducing inference cost per pull request by roughly half, and by over 90% from mid-year peak levels."
[^5]: David Abitbol at [AI Engineer NYC 2026](https://ai.engineer/nyc/2026/talks/revolut), [5:28 in the recording](https://www.youtube.com/watch?v=Ok6QdZHCcI8&t=328s): "And so our invoice is one-tenth of what we were spending on Anthropic and, um, OpenAI."
[^6]: Shopify Engineering: [How Shopify turns open models into task experts](https://shopify.engineering/open-model-task-experts)
[^7]: Airbnb Tech Blog: [Frontier quality at 1% of the cost: a production benchmark of LLM classifiers](https://airbnb.tech/ai-ml/frontier-quality-at-1-of-the-cost-a-production-benchmark-of-llm-classifiers/)
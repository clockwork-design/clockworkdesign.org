---
date: 2026-11-24T19:13:00
layout: content-page
stags: 
title: "2026-11-24: Setting up another AI chatbot that exports clean Markdown"
---

What is a good research AI chatbot backup for Claude, if you bump into Claude rate limits?

<!--more-->

{{% section-navigation %}}

## Why?

After some tweaking, I got Claude working fine for my research purposes/drafting research logs with static-site-ready Markdown. See [here](/research-logs/2026-11-24-copying-ai-chatbot-responses-as-clean-markdown-was-harder-than-i-thought-it-would-be/).

However, two things have caused me to start looking into other tools again:

- I started bumping into Claude's 5-hour usage limits (which had been one reason why I was trying to use ChatGPT initially, which evidently doesn't end up throttling text answers much). I could just pay for a subscription, I guess, but I figured before doing that, I'd take another stab at using the other chatbots too, and then switch off between them, and see if that could work.
- Claude does *not* pull any data from Reddit. I discovered this when trying to look at community consensus about key dwell times for timeless home row mods in keyboard layout design (which I know has a lot of discussion on Reddit, since I've read some of it), only to have no Reddit sources returned at all. For some things, not having Reddit might even be viewed as advantageous (since Reddit "answers" can sometimes be kind of hit or miss), but in other cases (especially hobbyist type communities), not having Reddit is terrible.

## My wandering path to Mistral Vibe

I started off by revisiting trying to make ChatGPT's export not stink by giving ChatGPT custom, prompt instructions, but no dice. 

{{% ai-chatbot-prompt %}}

Can you use specific settings to make ChatGPT's Markdown export clean? 

I mean in terms of avoiding `&#x20;`, and making all citations inline links rather than clickable pills

{{% /ai-chatbot-prompt %}}

{{% ai-chatbot-response chatbot="Google Search AI Mode" %}}

**Custom Instructions (Partial fix for links)**

Go to Settings > Personalization > Custom Instructions and add a formatting rule:

> Format all web citations as standard inline Markdown links [Publisher Name](URL) directly inside sentences. Never rely on citation pills or end-of-message source lists, and use standard ASCII spaces only.

This gets the model to write explicit Markdown links most of the time, though OpenAI's search system still occasionally injects citation pills alongside them and cannot stop the UI's copy button from generating &#x20;.

{{% /ai-chatbot-response %}}

That's not good enough for me.

Next, I looked a bit more into setting up a wrapper UI with a Google Studio API key, to guarantee clean Markdown. Rather than deal with TypingMind or self-hosted LibreChat, these desktop apps looked more promising:

- [Chatbox AI: Chat and Work with Multiple AI Models. All in One Place.](https://chatboxai.app/en)
- [Cloud Language Model Providers ~ AnythingLLM](https://docs.anythingllm.com/setup/llm-configuration/overview#cloud-language-model-providers)

They evidently offer Markdown export per-message.

At time of writing, apparently the only larger-provider cloud-based AI models that offer free rate-limited API usage are:

- Google (Google AI Studio)
- Mistral AI (La Plateforme)

These three require credit cards/token-based billing:

- OpenAI
- Anthropic
- xAI (Grok)

But then there is this:

> **API vs. Consumer Web Apps**: While ChatGPT, Claude, and Gemini search the web automatically in their web and mobile apps, *their raw APIs do not search the web by default*. If you connect an API key to a third-party UI like Chatbox, you must explicitly enable search grounding or a web-search tool plugin in that client.

That is... more config set up than I wanted. You definitely want the chatbots to be able to dynamically pull from live websites as part of their responses; I don't view it as particularly optional, for serious research.

So back to the drawing board I went. Since out-of-the-box Gemini straight up doesn't have Markdown export and ChatGPT's isn't reliable (even with custom prompt instructions)---and I had no luck with ChatGPT Markdown copy browser extensions, even though hypothetically maybe one could work (I never got one to consistently give me truly clean Markdown with a single click...)---I started looking at other options again.

My research suggested Perplexity might work. But Perplexity's copy button drops source links by default. You can download messages individually as Markdown files (which preserves source links), but that adds extra steps, and is way more tedious than a one-click copy Markdown to clipboard action. Furthermore, apparently giving Perplexity prompt instructions to inline citations does not consistently work either.

Next I decided to try Mistral. Initial research suggested that it exports clean Markdown, and can also have prompt instructions that make it inline sources cleanly. I added this to `Context > Instructions` in the the [Mistral web chat interface](https://chat.mistral.ai/) (Vibe):

> Format all citations as standard inline Markdown links using `[Source Name](URL)` directly inside the sentences; do not use footnote markers

And voilà, it works... except it actually made its subtitles Markdown headers, which interferes with document structure. Simple enough to fix though. Add this to instructions too:

> Never use Markdown headings (`#`, `##`, `###`). Format all section headers or titles as standalone bold text (`**Section title**`) instead. Ensure there is always a newline between these bold titles, and whatever immediately follows them.

After this, Mistral works perfectly for what I want it to do, and is similar to the Claude output format I previously had working. So for now, Mistral will be what I switch Claude off with when I hit the Claude rate limits (or just want to see what a different AI model thinks). So far it has given me pretty good answers.

Apparently, it doesn't have direct access to Reddit either (just like Claude), but it referenced Reddit posts enough in the responses I've gotten from it so far (from a public webpage index maybe?) that it seems fine for my purposes. So for now, I'm going to try and stick with it, and see if I feel like it will be sufficient in the long-term, when paired with Claude.

I like that in how I have things set up, both chatbots (i.e., Claude and Mistral Vibe):

1. Are completely free.
2. Are web chatbots, meaning nothing needs to be downloaded, but you can access them from any web browser.
3. Export completely clean per-response Markdown with a single click, with all source citations nicely inlined.
4. Can pull from live web sources as part of their answers.
5. Do not require any fancy or technical configuration, aside from specifying a couple global prompt instructions in either case. This means even non-technical folks should be able to get them set up in this fashion.

At some point I may see if I can configure Tampermonkey or whatever with user scripts to get ChatGPT and Gemini and Perplexity set up with single-click clean Markdown exports (with inline sources too!), but for now, I am going to see if the pairing of Claude and Mistral Vibe is good enough. So far, it seems like it will work fine.

{{% section-navigation %}}

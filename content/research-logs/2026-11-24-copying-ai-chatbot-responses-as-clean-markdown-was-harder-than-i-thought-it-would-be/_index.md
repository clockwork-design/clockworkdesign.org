---
date: 2026-11-24T19:01:00
layout: content-page
stags: 
title: "2026-11-24: Copying AI chatbot responses as clean Markdown was harder than I thought it would be"
---

To help in compiling these very research logs.

<!--more-->

{{% section-navigation %}}

## Overview of what my goal was

As documented [here](https://www.clockworkdesign.org/blog/2026-11-20-starting-to-practice-better-digital-hygiene-hopefully/), I want to start capturing cleaned-up versions of the the conversations I have with AI chatbots as part of my research workflow. A core part of this was going to be copying chatbot responses as Markdown.

So, as I sat down today to start using ChatGPT (which was what I initially decided to use as my main chatbot) to help me clear lingering questions on one my research topics... the very first response I copied had issues plural:

1. It was randomly adding `&#x20;` entities, which apparently encode regular spaces. That's well and good for HTML display, I guess, but it is no good at all for clean Markdown to be fed into a static site generator.
2. The Markdown export was messing up inline citations. On the ChatGPT web interface, these apparently get displayed in what are called "citation pills" (aka citation chips or citation badges), which are fancy interactive React components. All I want is to have sources exported as boring old `[text](url)` links, but the ChatGPT exporter is dumb and doesn't convert the citation pills into normal links. Instead, it just displays things in an obviously-not-what-you-want half-converted state.

## I tried and disliked browser extension solutions for exporting ChatGPT responses as Markdown

I tried like 5+ different browser extensions that claimed to support cleanly copying individual ChatGPT responses as Markdown, without these issues.

A couple hypothetically added additional copy buttons to the response toolbar (i.e., under the responses). But OpenAI must have updated the CSS selectors or something, because these straight didn't work for me. So those were out as options.

Some other options I rejected upfront because they only let you download things (even individual responses rather than whole conversations) as Markdown files. I don't want to download a file only to have to subsequently open it and copy it; that is way too much overhead. So I rejected all those.

Another option that was at the browser toolbar level (rather than trying to add buttons to the UI directly, which is subject to breakage issues apparently---cf. above) installed fine, but just didn't seem to work.

Finally, another toolbar option injected stuff I didn't want (like `## You said` and `## ChatGPT said` headers and whatnot), without a way to turn it off.

In the end, I was somewhat exasperated. I just wanted a one-click solution to copy AI chatbot responses as *clean* Markdown. Why is this so hard?

## I contemplated using wrapper UIs that definitely support proper Markdown export, but then rejected these too

Some research suggested using [LibreChat](https://www.librechat.ai/) or [TypingMind](https://www.typingmind.com/). Both of these things let you plug in an API key, and interact with AI chatbots via a wrapper UI. Supposedly, since there is no fancy UI stuff (given that these tools only ever receive responses via the APIs = no fancy React components injected, etc.), the Markdown export that these things support is completely clean.

However:

1. I decided I didn't want to mess with setting up API keys just for this. Aside from the fact that you can't even use the OpenAI and Anthropic models for free via API in any fashion (at least I don't think so?)---although apparently [Google AI Studio](https://aistudio.google.com/) allows free API access to models like Gemini 3.8 Flash, Gemini 3.5 Flash-Lite, Gemma 4, etc. with pretty generous rate limits, so it is possible to setup an API-dependent workflow with modern models, if you actually want to go down that path---it just seems like a hassle to go set this up.
2. I like that LibreChat is open source, but I don't like that I have to go through the hassle of setting up a local docker container to get going; it definitely does not "just work". TypingMind is more zero-setup, but has paywalls for stuff, and seems way too much like an effort to turn basic chatbot usage (like searching through past conversations) into something monetized by a third-party vendor (with too much marketing and salesmanship type stuff to my tastes). I'll vote with my feet and say no thank you to that.

## I settled on Claude, with a custom instruction to support properly formatted inline source citations

Apparently, out of the box, Claude does not have issues with half-formatted inline source citations polluting Markdown export... because it doesn't even try to convert them.

{{% ai-chatbot-prompt %}}

So the per-message copy button for Claude preserves in-line source citations, but makes them clean Markdown links?

{{% /ai-chatbot-prompt %}}

{{% ai-chatbot-response chatbot="Google Search AI Mode" %}}

No—Claude's per-message copy button completely strips out its interactive web-search citation badges rather than converting them into Markdown links. You avoid ChatGPT's broken citation tokens and `&#x20;` entity bugs, but you also lose the source URLs unless Claude wrote them as standard links in the text itself.

**How Claude's Copy Button Handles Links vs. Citations**

- Interactive Citation Chips (Stripped): When Claude runs a web search or Deep Research and attaches clickable source pills to sentences, clicking the copy icon removes those UI badges completely—leaving clean prose with no URLs attached.
- Standard Markdown Links (Preserved): If Claude writes `[Source Title](https://example.com)` directly inside the message body or in a "Sources" section at the end, the copy button preserves those exact Markdown links cleanly.

**Ways to Preserve Source URLs as Clean Markdown**

- Add a formatting rule to your prompt or Project instructions: Tell Claude to "format all citations as standard inline Markdown links `[Source Name](URL)` rather than relying only on search pills." Because the links become part of the raw text output, the built-in copy button will retain every URL.

{{% /ai-chatbot-response %}}

So basically, Claude's one-click button to export-response-as-Markdown does not suffer from the `&#x20;` issues, but still doesn't natively export inline source citations.

I tried the suggestion to add instructions to Claude, and that seems to work. In terms of how to do this, in the Claude chatbot web UI, click on your name (bottom left corner) > Settings > "Your Claude". Then, in the "Instructions" text box, add this sentence to your instructions for Claude:

> Whenever you use web search, embed clickable inline Markdown links `[source name](URL)` directly inside the paragraphs rather than relying on UI citation badges.

This has seemed to work for me, and checks all my boxes:

- Single-click copying AI chatbot responses to clipboard as cleanly formatted Markdown.
- Preserves inline source citations, rather than completely stripping out source citations. (I like being able to preserve in my research logs the ability to directly check the sources).
- Does not have `&#x20;` issues.
- Does not require any external tools that are likely to break with CSS selector changes and the like, or setting up any complicated self-hosted software, or interacting with external monetized wrapper UI platforms, etc.

See also this Reddit thread, which was sort of what confirmed to me that giving the Claude explicit instructions might actually work, in terms of preserving source links:

- [Export Claude Research result with the sources : r/ClaudeAI](https://www.reddit.com/r/ClaudeAI/comments/1roxy16/export_claude_research_result_with_the_sources/)

## Another custom instruction to add newlines after bold headers

After a bit, I also added this to my Claude config, since Claude kept exporting Markdown with bold headers immediately above paragraphs and lists, rather than with a newline between:

> In responses, always add full newlines between bold headers, and whatever comes immediately after them

{{% section-navigation %}}

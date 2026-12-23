---
date: 2026-11-24T19:09:00
layout: content-page
stags: 
title: "2026-11-24: Prot on \"Why Emacs\" from a philosophical point of view"
---

Introspectability and customizability as text editor design parameters.

<!--more-->

{{% section-navigation %}}

## Background: Important text editor features, and full editor programmability

A couple years back when I was investigating object-verb text editing grammars plus [Kakoune](https://kakoune.org/) and [Helix](https://helix-editor.com/), I got sucked down a bit of a rabbit hole comparing text editors. At some point I'll go track down my research links from that time, but I do distinctly remember trying to come up with a core list of "important features" that modern text editors should have. Something like:

- Support for implementing an object-verb text editing grammar, with first-order support for multiple selections (in the manner of Kakoune)
- LSP support for excellent IDE-like features across languages
- Tree sitter support for performant syntax highlighting, among other things
- DAP support for standardized debugging setups
- Etc.

At the time I was doing research, I had been fascinated by discussions of what is truly important to prioritize. For example, basically everybody seemed to agree that tree sitter and LSP servers were these huge innovations in text editing (cf. Kakoune's plugins for these things: [kak-tree-sitter](https://sr.ht/~hadronized/kak-tree-sitter/) and [kakoune-lsp](https://github.com/kakoune-lsp/kakoune-lsp); it is interesting to weigh the pros and cons of having these two specific things tightly integrated into the editor's core codebase vs. having to operate via IPC---Helix integrates them into its core codebase, while Kakoune keeps them separate, for example).

My memory is hazy now, but I distinctly remember coming across the idea of full editor programmability as part of this research kick. Like, the ability for even the smallest editor behaviors to be user-facing, and updatable not through some limited API, but directly accessible. Kakoune sort of has this by essentially pawning things off to external CLI calls (all glued together with shell scripts), but there was one specific quote about [Atom](https://en.wikipedia.org/wiki/Atom_%28text_editor%29) (not Emacs, ironically) that really made a lightbulb go off for me. It's driving me crazy that I didn't save the specific quote, but in trying to write this research log up, I found the quote that I think (?) may have been it:

{{% quote work="Can we have a thread were emacs afficionados discuss atom/vcode/sublime/etc?" workurl="https://www.reddit.com/r/emacs/comments/7em3qr/comment/dq6fhzy/" author="bastibe" authorurl="https://www.reddit.com/user/bastibe/" %}}

The thing that makes Emacs Emacs is its programmability. Most text editors and IDEs have preferences you can customize, but they are not programmable (or the APIs are so complicated that they are not worth the effort).

Enter Textmate, which allowed every user to write their own syntax tables, and bind arbitrary commands to key presses. This was great, and lead to a sort of Cambrian Explosion of usefulness. But it was ultimately limited by the fact that a buffer would only ever show the true contents of a file, which meant you couldn't implement hiding, overlaying, narrowing, or the like.

Atom really set our to be a modern Emacs I think. It is truly programmable in Javascript, and in principle, every web developer should be able to extend it. But for some reason, I haven't seen many non-trivial extensions yet. Maybe Atoms API is too complicated. Maybe the layer cake of Atom on top of a web browser, on top of a web server is too complicated. Maybe it just needs more time. Who knows?

But Emacs has a few more traits, that I don't see in Atom yet: Emacs was truly built from the ground up to be extensible. Every single command can be changed by the user, either by hooking into it, or by advising it, or by replacing it outright. And what is more, all of this is documented right within Emacs, and can be done while running the very program you are changing.

This, I think, is the true lesson of Emacs. And from my perspective, no other editor has learned it yet. That is not to say that they are not useful in their own right, though. Atom is maybe the first text editor that is simultaneously programmable and accessible to laymen, and deserves high praise for that. Sublime Text is a little slicker, but less programmable and closed source, and less accessible (configuration in text files). VScode seems less programmable as well (is it?), but it seems more performant, and provides more IDE-like features out of the box.

{{% /quote %}}


There are some other quotes along the same lines = Atom being fully hackable:


{{% quote work="Pulsar: A Community Effort to Revive the Atom Text Editor" workurl="https://news.ycombinator.com/item?id=33930402" author="MatthiasPortzel" authorurl="https://news.ycombinator.com/user?id=MatthiasPortzel" %}}

Atom was hackable from the ground-up. I use a VS Code extension called Customize UI that allows me to write custom CSS, but Atom supported custom CSS as a first-class feature.

{{% /quote %}}

{{% quote work="Pulsar - Successor of the Atom Editor" workurl="https://www.reddit.com/r/linux/comments/zjvcci/comment/j0j57a8/?force-legacy-sct=1" author="mauricioszabo" authorurl="https://www.reddit.com/user/mauricioszabo/" %}}

Atom is a hackable text editor. It's a text editor that you can create plug-ins that can basically change almost every aspect of the editor (with some limitations - it fall behind Emacs, for example, but it's more customizable than Vim in my experience).

VSCode is deliberately limited - there's literal code on the editor to avoid you "monkey-patching" the editor and hacking your way into the core, even it being Javascript (to the point I honestly don't know why VSCode even uses Electron), whereas Atom (and Pulsar) decided to embrace this experience - if you want to change, for example, how Autocomplete works, you simply fork the plug-in, change the elements keeping the API, and you'll be able to re-use all plug-ins that contribute to Autocomplete but in your own customized way.

{{% /quote %}}


There are also multiple other similar quotes in this Hacker News thread:

- [Atom | Hacker News](https://news.ycombinator.com/item?id=7308071)

In some ways, the idea of having a fully hackable editor *without* the lisp learning curve sounds nice. (Not that I love JavaScript particularly as a language, mind you). But the truth is, hackable as Atom was before its demise, it still was not Emacs, which has been built from the ground up to be hackable. Consider again this quote: "[In Emacs,] [e]very single command can be changed by the user, either by hooking into it, or by advising it, or by replacing it outright. And what is more, all of this is documented right within Emacs, and can be done while running the very program you are changing." That is the power of Emacs.

All of this means Emacs isn't simply a text editor; it is a fully-extensible lisp compiler. The things are different.

## Prot's write ups about the philosophy behind Emacs

At any rate, eventually the hackability factor led me straight to Emacs, and I stumbled across Prot's videos and site.

Again, it bugs me that I can't remember the exact content, but I just remember reading/watching some of Prot's stuff, and feeling like it all clicked. Maybe something from these?

- [Why I switched to Emacs | Protesilaos](https://protesilaos.com/codelog/2019-08-11-why-emacs-switch/)
- [EmacsConf 2021: How Emacs made me appreciate software freedom | Protesilaos](https://protesilaos.com/codelog/2021-12-21-emacsconf2021-freedom/)
- [Vlog on Emacs documentation culture | Protesilaos](https://protesilaos.com/codelog/2019-10-20-emacs-doc-culture-gnu/)

Ever since, I sort of decided that Emacs is the endgame. In the meantime I have been limping by with an amalgamation of other tools (VSCode for text editing, Source Tree for Git, Everything Search for file search, AnyTXT for full-text search, etc.) that do not tightly integrate with each other or have the other desirable properties that well-designed Emacs packages and major modes have (like being fully introspectable and customizable). I should be clear that I've been productive even so; I would not want to give the impression that this was not so. But there is not the same level of consistency and deep integration.

At any rate, the main thing I wanted to get in writing is just that the underlying philosophy being discussed here *just makes sense*. Every few months I'll have a spare minute and revisit this subject, just to remind myself that eventually I want to move in this direction. What Emacs allows in its introspectability and customizability (through excellent documentation, the ability to instantly "peer behind the curtain" at editor internals, and then live-modify them at will) is just something that other applications do not allow. In the long-term, this means that Emacs can be made to fit your circumstances like a well-tailored piece of clothing, in a way that other applications simply cannot compete with. Because their underlying architecture does not support that level of programmability.

So yes indeed, there *are* things to consider when choosing text editors. But it is not just tree sitter and LSP server support (important as these things may in fact be). Those are only the surface level.

{{% section-navigation %}}

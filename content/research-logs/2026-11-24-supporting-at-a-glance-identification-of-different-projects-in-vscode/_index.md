---
date: 2026-11-24T19:04:00
layout: content-page
stags: 
title: "2026-11-24: Supporting at-a-glance identification of different projects in VSCode"
---

Color-coding different VSCode workspaces.

<!--more-->

{{% section-navigation %}}

## Background

I regularly have multiple projects open in different editor windows:

- My admin organization project, that contains my main task list where I track to-dos, and some other general admin files
- My Bible study website (bibledocs.org)
- My design website (clockworkdesign.org)
- A project to automate the generation of audio prayer list slide decks every day

At present, my workflow is have these projects open on different virtual desktops, so I can instantly switch to whatever virtual desktop I need, across these different things, and have all the related windows organized there. (By convention, I keep email/Signal/WhatsApp/Discord/other chats and Spotify = my music app clustered on the same virtual desktop as my task management project).

## The issue I wanted to solve

I always keep my editor window on my left monitor (I typically run two 1080p monitors side-by-side in landscape orientation, although the same concept would apply to the left window on an ultra-wide monitor, if you use one of those).

By default, I had a hard time instantly knowing what virtual desktop I was on, because all windows in my text editor looked the same = the left screen always looked identical at first glance, unless I spent the time to squint at the contents of whatever editor tab was open. I wanted to, at a glance, be able to tell what project I was looking at = what virtual desktop I was on.

## The solution I came up with

I still mostly use VSCode, at present. (I'd like to switch to [Emacs](https://www.gnu.org/software/emacs/) full-time at some point, but alas, have not managed to do it yet).

There is a VSCode plugin that makes this simple:

- [Peacock - Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=johnpapa.vscode-peacock)

Credit to this article, which is where I got the plugin recommendation from:

- [VS Code: different color themes for different projects 🌈 - DEV Community](https://dev.to/mkubdev/visual-studio-code-different-color-themes-for-different-projects-467k)

Basically, the idea is you assign each project folder you open in VSCode a specific "project color", and then every time you open that folder in VSCode, it uses that color for the top, left, and bottom bars in the UI, making different projects easily distinguishable at a glance.

It's a simple concept, but I've found that it helps a lot in practice. That's all there is to it.

{{% section-navigation %}}

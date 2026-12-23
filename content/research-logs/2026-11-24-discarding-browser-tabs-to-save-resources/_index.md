---
date: 2026-11-24T19:10:00
layout: content-page
stags: 
title: "2026-11-24: Discarding browser tabs to save resources"
---

Sleeping tabs frees up memory. No more Chrome eating (as many) gigabytes of RAM.

<!--more-->

{{% section-navigation %}}

## Background

I regularly end up with a bunch of browser tabs open, which can eat up a lot of computing resources (like CPU and especially RAM).

Google Chrome has a built-in memory saver feature that puts inactive tabs to sleep. However, I decided I wanted something that would 1) more aggressively put inactive tabs to sleep, 2) give me the ability to put tabs to sleep on demand (i.e., through the extension menu, I want to be able to do things like "put to sleep all tabs but the current one", or "put to sleep all windows but the current window", etc.).

This being the case, I set out to find a browser extension to basically supercharge tab discarding.

## What I settled on

This Chrome extension seems to work fine:

- [Auto Tab Discard - Chrome Web Store](https://chromewebstore.google.com/detail/auto-tab-discard/jhnleheckmknfcgijgkadoemagpecfol?hl=en)
- [Auto Tab Discard :: WebExtension.ORG](https://webextension.org/listing/tab-discard.html?version=0.7.3&type=install)

Something I appreciate:

{{% quote work="Auto Tab Discard" workurl="https://webextension.org/listing/tab-discard.html?version=0.7.3&type=install" author="webextension.org" authorurl="https://webextension.org/" %}}

The extension uses a native method, so when you restore your browser from a crash, a discarded tab behaves like any other open tab in your browser. There are no additional steps or special considerations to take into account when restoring your browser.

One of the main benefits of this extension is that it uses the native method for tab discarding, rather than custom methods such as replacing the page with an internal one. This means that when the browser discards a tab, it behaves like a normal open tab. Even if you remove the extension, the discarded tabs will still be accessible and behave like any other open tab in the browser.

{{% /quote %}}

{{% section-navigation %}}

---
date: 2026-11-24T19:02:00
layout: content-page
stags: 
title: "2026-11-24: Google-Docs-esque collaborative editing of Org Mode files in Emacs"
---

To supportive collaborative editing of static site generator website content, without file conflicts

<!--more-->

{{% section-navigation %}}

## The motivation

Eventually I want to support a workflow wherein myself and content freelancers can seamlessly work within my content files at the same time, without worrying about having to push/pull in Git or worry about file conflicts in Dropbox (which is something we currently face; we currently use Dropbox not Git). Basically, I want Google-Docs-esque conflict-free collaborative editing, but for the plaintext content files that get fed into my static site generator.

Since I eventually want the content files in Org not Markdown, I started researching how to make this happen with Org files.

## Collaborative editing is actually hard to implement effectively

Collaborative editing is actually a pretty challenging technical problem to solve. Google Docs "just works" (so maybe you've never thought about it), but it is actually on the hard side. To get a feel for what I mean, you might get a sense of the scale by reading this blog post:

- [Collaborative Text Editing without CRDTs or OT - Matthew Weidner](https://mattweidner.com/2025/05/21/text-without-crdts.html)

## Initial research findings: crdt.el

See this Hacker News thread, where `crdt.el` gets recommended over the older `rudel` package:

- [Collaborative Editing Options for Emacs | Hacker News](https://news.ycombinator.com/item?id=28263314)

The crdt.el project home:

- [Qiantan Hong / crdt.el · GitLab](https://code.librehq.com/qhong/crdt.el)

To see an example of `crdt.el` in action, it gets demoed at about ~02:18 of this presentation:

- [EmacsConf - 2023 - talks - Collaborative data processing and documenting using org-babel](https://emacsconf.org/2023/talks/collab/)

## Does crdt.el support multiple cursors via the macrursors package (which is, IMO, the most scalable way to support multiple cursors in Emacs)?

Seems like the answer is maybe, but needs verification:

{{% ai-chatbot-prompt %}}

When using the crdt.el package in Emacs ([https://code.librehq.com/qhong/crdt.el](https://code.librehq.com/qhong/crdt.el)), if you make edits at multiple locations at the same time using the macrursors package ([https://github.com/corytertel/macrursors](https://github.com/corytertel/macrursors)), what happens?

Basically, does the crdt.el package support multiple cursor edits via the macrursors package?

{{% /ai-chatbot-prompt %}}

{{% ai-chatbot-response chatbot="Claude" %}}

I couldn't find any documentation, issue, or discussion that tests the two together, so this is my reasoning from how each package works, not a confirmed result.

**It should mostly work**

[Macrursors](https://github.com/corytertel/macrursors) is a deferred system: it records one keyboard macro while you edit at your real cursor, and only when you finish does it replay that macro at each fake cursor, which are just overlays. From the buffer's point of view, those replayed edits are ordinary insertions and deletions made one after another. crdt.el works by hooking buffer changes and turning each into a CRDT operation sent to peers (its [README](https://github.com/zaeph/crdt.el) describes it as real-time collaborative editing for shared buffers). The macro replay should look to crdt.el like fast typing in several places, so the changes should propagate to everyone in the session.

**Where I'd expect trouble:**

- **Live feedback.** With macrursors, peers see nothing until you finish, then a burst of edits all at once. That is expected behavior, not a bug.
- **Macro replay.** macrursors [warns that it is early-stage software](https://github.com/corytertel/macrursors) and has to temporarily disable some minor modes during replay. Large replays could stress crdt.el's per-change bookkeeping or produce a noticeable lag.
- **Other users' cursors.** crdt.el draws remote users' cursors and regions as overlays in the same buffer. Commands that mark by overlays, or replayed edits that jump around the buffer, could interact oddly with them. This is a guess, not something I found documented.
- **Undo.** Undo in a shared buffer is its own tricky area for crdt.el, and undoing a whole macro replay is an untested case.

The most reliable way to find out is a quick two-instance test: start a crdt.el session in one Emacs, join from a second, and run a small macrursors edit (for example `macrursors-mark-all-lines`, type something, then `macrursors-end`). Compare the buffers afterward, and check `*Messages*` for errors. If something diverges, the [crdt.el repository](https://code.librehq.com/qhong/crdt.el) is the place to report it, with the exact steps.

{{% /ai-chatbot-response %}}

I doubt I'd be doing crazy multiple cursor stuff in my main prose content files, but if you global rename a variable or something via `macrursors` in a code file, I could see it definitely being something that could happen.

I guess regular find and replace (cf. Emacs's [`M-x replace-regexp`](https://www.gnu.org/software/emacs/manual/html_node/emacs/Regexp-Replace.html)) has the same problem re: bulk updates maybe interacting strangely with the CRDT implementation? I don't know. This is all bit from the armchair at the moment.

## Manually launching and manually connecting to sessions seems way too fiddly

I get that this makes it more like [VSCode's Live Share](https://marketplace.visualstudio.com/items?itemName=MS-vsliveshare.vsliveshare), but I want something more like Google Docs or Microsoft 365 where there is an online directory of files, and anybody who has access to the directory can open the files for editing. If someone else happens to already be editing the file, then they can both make edits collaboratively without introducing file conflicts. Think of this as a background conflict-prevent safeguard, all without having to mess with formal version control commits.

{{% ai-chatbot-prompt %}}

Would it be possible to somehow make a system built on top of crdt.el behave like Google Docs or Microsoft 365 in the sense of making it so that any time someone opens a file for editing, they would inherently open it in collaborative editing mode? Meaning across your organization, you would never have risk of file conflicts?

{{% /ai-chatbot-prompt %}}

{{% ai-chatbot-response chatbot="Claude" %}}

Technically yes as a prototype, but crdt.el's design would fight you at organization scale. Here is what it would take and where it breaks down.

**What you'd build**:

- **A central always-on host.** crdt.el sessions are hosted by one Emacs process that acts as the authority. For this you'd run a headless Emacs daemon on a server that hosts a session and owns the canonical copy of every file.
- **An auto-join hook.** Something on `find-file-hook` (or a `find-file-noselect` advice) would check whether the file lives in a managed location and, if so, connect to the server and open the shared buffer instead of a local one.
- **Server-side saving.** The server would write buffers to disk (autosave plus explicit saves), so there is one writer and no conflicting copies.

That gets you the core Google Docs behavior: everyone edits one live document, so file-level conflicts can't happen.

**Where it gets hard**:

- **Out-of-band changes.** Anyone who edits the file with another editor, or runs `git pull`, `git checkout`, or a formatter on the server's copy, changes the file without going through the CRDT. The server would have to detect this and turn it into a diff of operations. That is doable but fragile, and it's the biggest practical problem if the files live in git repos.
- **No offline editing.** crdt.el needs a live connection. Google Docs and Microsoft 365 let you keep editing offline and merge later, which requires a CRDT that supports long-lived divergent replicas, like Automerge or Yjs.
- **Weak access control.** crdt.el authenticates with a per-session password and has no built-in per-file or per-user permissions, so you'd have to build that. Its transport is also plain TCP; the project suggests SSH port forwarding or tuntox, so you'd want TLS or tunnels.
- **Scale and robustness.** A single Emacs process serving a whole organization's files is a single point of failure. crdt.el also requires everyone to run the same version, per its own README warning, and it was designed for small collaborative sessions, not hundreds of users.
- **Text only.** It shares buffers, so it works for source and prose but not for binary formats like Word, spreadsheets, or images.
- **Version history.** Google Docs gives you revision history and per-user attribution. You'd have to add that, probably by committing snapshots from the server.

**Practical advice**:

For a team that lives in Emacs and edits text or code, a small version is realistic: one server, one session per project, auto-join on files under that directory. For a whole organization, you'd more likely build on a CRDT library such as Yjs or Automerge, with an Emacs client for it, or use an existing sync server, and keep crdt.el for ad hoc pairing. If you're curious, I can sketch the auto-join hook and the headless host setup.

{{% /ai-chatbot-response %}}

{{% ai-chatbot-prompt %}}

So changes that git makes on the server's copy of the file do not play nice with the CRDT? But so long as the server is running crdt.el, why can't the server's copy of the file change?

{{% /ai-chatbot-prompt %}}

{{% ai-chatbot-response chatbot="Claude" %}}

The server's copy *can* change. The problem is that, with crdt.el, the file on disk is not the source of truth. The live Emacs buffer is, and the CRDT state is built from edits made to that buffer. The file is just a snapshot the server writes out from time to time.

So when git changes the file on disk, nothing tells the CRDT. Two things can then go wrong:

1. **The change is invisible.** The buffer still holds the old content, with whatever people are typing into it. The next time the server saves, it overwrites git's change with the buffer's content. Git's update is silently lost, or git will see unexpected modifications on the next status check.
2. **The change is picked up the blunt way.** If the server's buffer notices the file changed (via `auto-revert-mode` or a file-notify handler), it reverts the buffer to the disk contents. Whether that works depends on how the revert is done. A plain `revert-buffer` replaces the whole text, which the CRDT would see as "delete everything, insert everything." That discards the identity of every character, so other users' cursors jump, any in-flight edits from peers conflict with the replacement, and unsaved collaborative work can vanish. I haven't verified how crdt.el handles a revert specifically, so treat that as the likely behavior, not a documented one.

What you'd want instead is to treat a disk change as just another edit. The server would compute the minimal difference between the buffer and the new file contents and apply only those insertions and deletions to the buffer. Emacs's `replace-buffer-contents` does something like this, and since it works through normal buffer edits, crdt.el would broadcast them as normal operations and unchanged text would keep its identity.

That still leaves a real merge problem. Suppose the buffer has unsaved collaborative edits, and git also changed the file on disk. You now have two diverging versions of the file, and neither is a simple descendant of the other. Applying the diff against the buffer would mix them with no notion of a common ancestor. Git handles this with a three-way merge, but the CRDT doesn't know about git's base version. A `git checkout` of another branch makes it worse, because it rewrites the whole file and the "diff" is effectively everything.

So the options are:

- **Make the server the only writer.** People never run git operations directly on the shared copy. A server-side process snapshots the buffers and commits them, and branch changes happen through a controlled path that closes and reopens the shared buffers.
- **Support disk changes with a diff-and-apply step.** This works when disk changes are rare and mostly non-conflicting, such as a formatter run or a small pull, as long as you accept that concurrent unsaved edits may need manual reconciliation.

The first is far simpler and is how most hosted collaborative systems work: the shared document is canonical, and everything else is exported from it.

{{% /ai-chatbot-response %}}

{{% ai-chatbot-prompt %}}

By "make the server the only writer", what exactly do we mean? That through git/version control, this copy is the only one ever committed/pushed, meaning git will never cause the file to be changed on disk in practice?

{{% /ai-chatbot-prompt %}}

{{% ai-chatbot-response chatbot="Claude" %}}

Close, but with one refinement. The rule isn't "this copy is the only one ever committed or pushed." It's that nothing except the server's Emacs process ever *modifies files in the working tree*.

**Safe operations (read the files, don't change them):**

- `git add`, `git commit`, `git push`, `git status`, `git diff`, `git log`

A server-side job can commit snapshots of the buffers as often as you like without upsetting the CRDT, because committing only reads the working tree.

**Unsafe operations (rewrite files on disk):**

- `git pull` (merge or fast-forward), `git merge`, `git rebase`, `git checkout <branch>`, `git reset --hard`, `git stash pop`, `git cherry-pick`

Each of these can change files out from under the live buffers.

That leaves the question of how upstream changes get in, since other people might push to the same remote from outside the collaborative setup. A few ways to handle it:

1. **Make the server the only path to the remote.** Everyone works through the shared session, and the server is the only thing that commits and pushes. No outside changes ever arrive. This is the clean version, but it only works if your whole team really lives inside the system.
2. **Controlled ingest.** When outside changes need to come in, the server does it deliberately: warn users, save and close the affected shared buffers (or the whole session), run the pull or merge, then reopen. This is a brief interruption, like a maintenance window, but it's safe.
3. **Diff-and-apply.** The server pulls into a separate clone, computes the difference against what it has, and applies that to the live buffers as normal edits. It's more work and has the merge-conflict problem I described earlier, but it avoids downtime.

**Branches** are the other awkward case. One working tree is one branch, so if two people want different branches at once, you'd run separate working trees (for example with `git worktree`), each with its own shared session. Switching branches inside a single shared session would rewrite every file at once.

In short: the server's Emacs owns the files, git is used to record and publish what's in them, and anything that would push changes the other direction goes through a deliberate, controlled step.

{{% /ai-chatbot-response %}}


Seems like this would work fine in practice, assuming all content changes are made by either me, or my content freelancers, all of whom would be accessing a shared server's copy of the files via a crdt.el session, with Emacs hooks set up automatically to jump into the sessions when these specific files are opened.

Will I do anything like this in the short term? Probably not. But it is something to look into in the longer term.

## Is there an easier approach in the short term?

As of current time of writing in November 2026, both Google Drive and OneDrive now natively support editing Markdown files in the browser without converting them. (Dropbox still does not; shame on Dropbox). However, real-time multi-user co-authoring is strictly limited to the browser UI on both platforms. Local desktop editors (like VSCode and Typora) write directly to the disk as plain text and do not connect to Google's or Microsoft's real-time co-authoring engines.

Upshot: In the shorter term, if I were to move the content onto Google Drive or OneDrive, then so long as I keep the file format as Markdown and me and the content freelancers always work through the browser UI for file editing, we could achieve the same effect as crdt.el with *far* less setup.

In the long term I think I'd still want to 1) support me editing the files in Emacs, for obvious reasons, and 2) support Org as the file type, rather than Markdown, also for obvious reasons. But for people who don't care about these factors, using Google Drive or OneDrive + editing Markdown files only in the browser UI might prove to be a great solution to multi-author concurrent editing workflows that can still publish via committing to Git repos (that then trigger static site generator builds via continuous deployment; cf. Netlify), just like normal, assuming you 1) don't have multiple branches for content drafting, and 2) don't support incoming changes (from pulls or merges). Most website content production honestly doesn't need fancy version control workflows, in my opinion, so I think this setup would work great for lots of folks.

{{% section-navigation %}}

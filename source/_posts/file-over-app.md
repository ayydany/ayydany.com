---
title: 'File Over App (and the Apps I Keep Building Anyway)'
date: 2026-12-05 10:10:05
tags:
  - thoughts
  - obsidian
  - dotfiles
---

In {% post_link how-i-use-obsidian-part-1 'the first part of my Obsidian series' %} I mentioned file over app in one paragraph and said I follow it fully. It deserves more than a paragraph, and "fully" deserves a closer look.

The idea isn't mine. It comes from [Steph Ango](https://stephango.com/), who helps make Obsidian, in a short essay called [File over app](https://stephango.com/file-over-app). It takes about a minute to read, so go do that. I'll wait.

## The idea

If you want the things you make to last, they have to be files you control, in formats that are easy to retrieve and read. Apps come and go. In Ango's words, "Apps are ephemeral, but your files have a chance to last."

The essay reaches for hieroglyphs: what was carved matters far more than the chisel. It also applies the rule to Obsidian itself. Ango calls it a delusion to think the app will last forever, and says the plain text files are the part designed to last. I like a philosophy that is willing to bury its own author's product.

It is also a request to the people who make tools: accept that your software is temporary, and let people own their data.

## My version

My twist is less noble. I love apps. I love dashboards, automations and scripts that fill things in for me. I am never going to sit in front of a folder of bare text files, feeling pure.

So the way I read it is "file *under* app". Build whatever you like on top, as long as the thing underneath still makes sense after you delete everything above it.

## The delete test

Imagine the app disappears tonight. What can I still read tomorrow?

My game notes are the easy case. Each one is a Markdown file with frontmatter:

```yaml
title: "RoboCop: Rogue City - Unfinished Business"
developer: "Teyon"
playing_status: playing
start_date: 2026-11-11
playtime_hours: 1.7
```

Any text editor opens that, and you don't need a manual to guess what `playtime_hours` means.

The dashboards on top are another story. They are built with DataviewJS and Bases, and without Obsidian they stop being dashboards. I'd lose the cards, the tables and a fair number of evenings. I would not lose a single game, date or rating, because none of them live in the dashboard.

That's the line I care about. A view can be disposable. The data can't.

## It isn't only notes

I {% post_link my-dotfiles-outgrew-gnu-stow 'moved my dotfiles from GNU Stow to chezmoi' %} this year. I had built a Python installer around Stow, and the migration made it obsolete. The `.zshrc`, the Kitty config and the Neovim files came along, because they were ordinary text in a Git repository. Some picked up chezmoi's naming and templating on the way, which is a small tie to the new tool that I accepted knowingly.

This blog works the same way. I write each post as a note in my vault, a script copies it into the site, and [Hexo](https://hexo.io/) turns it into pages. If Hexo goes away, I have a folder of Markdown and a weekend project.

## Where I cheat

Plain files don't make you immune.

Obsidian's `[[wikilinks]]` and image embeds aren't standard Markdown, which is why my sync script has to translate them before the site understands them. My frontmatter only means something consistent if I keep the property names consistent. And a DataviewJS script is a plain text file too, but being able to read it in 2060 is very different from being able to run it.

So "it's all text" is where the question starts. The better one is whether the text still makes sense by itself.

## What I ask before adopting a tool

- Where does my data actually live?
- Can I open it with something else?
- If the tool vanishes, do I lose information or only convenience?

Losing convenience is annoying. I can rebuild it, and knowing me, I'd enjoy that far too much. Lost information stays lost.

Read [Ango's essay](https://stephango.com/file-over-app). Then pick the app you'd miss most and run the delete test on it.

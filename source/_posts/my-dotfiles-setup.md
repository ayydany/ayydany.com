---
title: 'My Dotfiles Setup: A Tale of Two Systems'
date: 2026-03-23 15:00:00
tags:
  - thoughts
  - automation
  - dotfiles
layout: post
---

## The struggle is real

Juggling two computers was a bit of a pain. I had my Arch Linux workstation (KDE Plasma for the win) and a MacBook for when I actually needed to move around, and they felt like two complete strangers.

I'd hop on the Mac, try a Zsh alias I had *just* made on Linux, and... command not found. Then I'd spend twenty minutes copying files over by hand like it was 2005. I had "final" config files scattered across random GitHub repos, and tbh it was a mess.

## One repo for everything

At some point I had enough. I didn't need more repos, I needed a system. So I did what any self-respecting data freak would do and put everything in one place.

Now I have a single `dotfiles` repository that handles everything. Instead of a giant pile of hidden files, it's organized into packages and profiles, a bit like this:

```text
dotfiles/
├── packages/
│   ├── arch-kde/
│   │   └── zsh/
│   ├── macos/
│   │   └── zsh/
│   └── shared/
│       └── vim/
└── install.py
```

The `shared` stuff is the best part. My Vim config doesn't care what OS I'm on, so why should I manage it twice?

## GNU Stow

So how do these files actually get where they need to go? With GNU Stow.

I know, it sounds like some dusty old server tool, but it works really well. It's basically a symlink manager. You tell it where your config is and it "stows" it into your home directory. The system thinks the file is right there in `~/`, but the real one is sitting in my Git repo.

A simple stow command looks like this:

```bash
# Stow the zsh package into the home directory
stow -t ~ zsh
```

And just like that my `.zshrc` is where it needs to be, and any change I make is tracked. No more copying stuff by hand, no more "config_v2_final_REALLY_FINAL.conf".

### The overkill script

Because I can't just leave things simple, I wrote an `install.py` script that wraps around Stow. It's a bit overkill. It uses multi-threading to check for conflicts and stow packages in parallel:

```python
with concurrent.futures.ThreadPoolExecutor() as executor:
    futures = [
        executor.submit(simulate_package, stow_args, action_args, pkg, cwd)
        for pkg in packages
    ]
    # Wait for all simulations to finish...
```

Why? Because waiting three seconds for a symlink is three seconds too long.

It also keeps me honest by checking that my favourite tools are actually installed, stuff like `zoxide` (my replacement for `cd`), `thefuck` (for fixing typos) and `fzf`.

## Arch and macOS, playing nice

The tricky part was getting Arch and macOS to get along. I didn't want a huge, messy `.zshrc` full of "if this is a Mac, do this" checks, that's just trading one headache for another.

So I use profiles. My `install.py` script (which I'm pretty proud of, badum-tssss) detects which machine I'm on and only stows the packages that belong there.

{% asset_img dotfiles_logo.png dotfiles %}

Now it doesn't matter if I'm at my desk on Arch or at a cafe with the MacBook, everything feels the same. My aliases work, my prompt is the same, and I can get back to work instead of fighting with my terminal.

It took a bit of setup, but man, it was worth it. If you're still copying configs by hand, do yourself a favour and check out Stow!

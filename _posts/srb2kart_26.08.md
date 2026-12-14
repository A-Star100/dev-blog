---
title: "SRB2Kart's 2nd runtime upgrade"
excerpt: "Quite a while ago, I made a PR about an upgrade to freedesktop 25.08. And now, it was time for 26.08!"
coverImage: "/assets/blog/srb2kartruntimeupgrade_2/82821980-5620bd00-9ea5-11ea-9eec-2835ebb2a262.png"
date: "2026-12-13"
author:
  name: Anirudh Sevugan
  picture: "/assets/blog/authors/anirudh.png"
ogImage:
  url: "/assets/blog/srb2kartruntimeupgrade_2/82821980-5620bd00-9ea5-11ea-9eec-2835ebb2a262.png"
---

Quite a while ago, I made a PR about an upgrade to freedesktop 25.08.
And now, it was time for 26.08! The gamescope pull request I made earlier was closed (by me), and some of its changes were split
into other PRs. I also got added as a maintainer to the repo :D

This time, the `unzip` library was actually deprecated and made as a symlink to a newer library.
But when booting up the game, it thought the SRB2 IWAD (contains pretty much all the assets the game needs to even load) was in the home directory OUTSIDE the sandbox for some reason.
And since it wasn't there, it simply failed to launch. Using `bsdtar`, another compression and decompression library, fixed it... for some reason.

The old gamescope library used was also deprecated, BUT the new one happened to work after it was tested by a Flathub admin.

My old Linux x64 hardware was actually a MacBook Air on t2linux (great project by the way!), but its battery has degraded a lot, and the display flex cable is kind of broken,
so if you hold the screen in a certain way, lines start to show up on EITHER Ubuntu or macOS. It also stopped hardware accelerated DRM sources (like Netflix) from working.
Safe to say it's pretty much cooked now.

So now, I normally use my Raspberry Pi. But that's far, far slower than the Air. But at least its real arm64 hardware not on a VM, that's something.
But I still primarily test on a VM.

Anyway, peace out!

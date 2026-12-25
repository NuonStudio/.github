<p align="center">
  <img src="./assets/nuonstudio.svg" width="80" alt="" />
</p>

<h1 align="center">NuonStudio</h1>

<p align="center">
  <strong>Native apps. Light by design.</strong><br />
  We’re an independent software studio building desktop apps with Nuon, our own rendering engine written in Rust.
</p>

<p align="center">
  <strong>English</strong> · <a href="https://github.com/NuonStudio/.github/blob/main/profile/README.zh-CN.md">简体中文</a>
</p>

## [GitUI](https://nuonstudio.github.io/gitui/)

**Every frame counts. So does every watt.**

We built our Git client for Mac in Rust, right down to the renderer, with a goal of zero dropped frames while scrolling. On Apple Silicon, laying out 5,000 commits takes about **1.2 ms**. Switching commits takes **under 1 ms** of partial redraw time. Pause to read and the refresh timer stays off, with **0% CPU** measured at idle.

Edit a change right in the diff or open the built-in editor. **GitUI Pro** adds native Markdown previews and semantic diffs. Connect to a server over SSH and work with the same commit graph, editor and terminal.

## [Nuon Engine](https://nuonstudio.github.io/nuon/)

**Always ready. Rarely busy.**

Nuon combines ν (nu), the symbol for the neutrino, with “on.” Our in-house Rust engine renders entirely on your device. Its smallest embedded core is about **26 KB**. On Mac, it draws only the regions that change, directly with Metal and without a WebView.

[Website](https://nuonstudio.github.io/) · [Licensing and inquiries](mailto:nuonstudio.dev@gmail.com)

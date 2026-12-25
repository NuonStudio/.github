<p align="center">
  <img src="./assets/nuonstudio.svg" width="80" alt="" />
</p>

<h1 align="center">NuonStudio</h1>

<p align="center">
  <strong>轻快的体验，从底层开始。</strong><br />
  我们是一家独立软件工作室，基于自研的 Rust 渲染引擎 Nuon，打造轻量的原生桌面应用。
</p>

<p align="center">
  <a href="./README.md">English</a> · <strong>简体中文</strong>
</p>

## [GitUI](https://nuonstudio.github.io/gitui/)

**每一帧，都要快。每一瓦，都要省。**

我们用 Rust 从渲染引擎写起，目标是让这款 Mac Git 客户端在连续滚动时也能做到零掉帧。在 Apple Silicon Mac 上，5,000 条提交的图布局约需 **1.2 毫秒**，切换提交时局部重绘 **不到 1 毫秒**。停下来读代码，界面停止定时刷新，空闲 CPU 占用实测为 **0%**。

审阅时发现问题，直接在差异块里改，或打开内置编辑器。**GitUI Pro** 还支持原生 Markdown 预览与语义对比。通过 SSH 连接远程服务器，依然用熟悉的提交图、编辑器和终端工作。

## [Nuon 引擎](https://nuonstudio.github.io/nuon/)

**随时响应，无需时刻运转。**

Nuon 的名字来自中微子的符号 ν（nu）和 on，寓意轻盈与随时响应。这款纯 Rust 自研 2D 引擎在设备本地完成渲染，嵌入式最小内核约 **26 KB**。在 Mac 上，它直接通过 Metal 绘制界面，只重绘发生变化的区域，无需 WebView。

[官方网站](https://nuonstudio.github.io/) · [合作与授权咨询](mailto:nuonstudio.dev@gmail.com)

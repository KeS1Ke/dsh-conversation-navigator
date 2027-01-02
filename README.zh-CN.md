<h1 align="center">DSH 会话导航</h1>

<p align="center">
  <strong>在长对话里找到上次的决定，跳回原文，再回到最新一轮。</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/DSH%20Web-505eca" alt="DSH Web" />
  <img src="https://img.shields.io/badge/pnpm-a76b09" alt="pnpm" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/MITNC--1.0-555" alt="MITNC-1.0" /></a>
</p>

<p align="center">
  <a href="README.md">英文版</a> · <strong>简体中文</strong>
</p>

<p align="center">
  <a href="#找回一条决定">找回一条决定</a> · <a href="#四种显示方式">四种显示方式</a> · <a href="#安装">安装</a> · <a href="#常见问题">常见问题</a> · <a href="GUIDE.zh-CN.md">完整指南</a>
</p>

<p align="center">
  <img src="assets/modes/mode-main.png" width="245" alt="按轮次展开的大纲" />
  <img src="assets/modes/mode-no-round.png" width="245" alt="逐步浏览对话轨迹" />
  <img src="assets/modes/mode-minimal-expand.png" width="245" alt="悬停展开极简导航" />
</p>

## 找回一条决定

一段会话里运行了几十次命令，想找之前约定的导出格式，可以直接从导航面板搜索。

1. 点击左上角的搜索图标，输入「导出」。只有你的提问和助手的正文参与匹配，命令输出、工具调用和推理内容会被跳过。
2. 悬停在命中项上查看完整问题，点击正文跳回原文。右侧箭头可以展开这一轮的回复、命令与工具步骤。
3. 向下阅读时，高亮会跟随当前位置。点击 **回到最新** 继续对话。

插件从 DSH 当前会话读取消息顺序。切换工作区或会话后，大纲会跟着重建。历史消息按需载入，可以选择 **加载更早** 逐页查找，也可以一次 **加载全部**。

## 四种显示方式

- **显示轮次**。每个问题占一行，适合回顾讨论脉络。查完细节可点击 **全部折叠**。
- **隐藏轮次**。每个步骤单独显示，用颜色区分提问、回复、工具和压缩点。
- **极简靠右**。平时只显示位置指示条，悬停时展开导航。
- **极简靠左**。将指示条放到左边，为右侧其他面板留出空间。

在前两种模式下，按住标题栏可以拖动面板。浏览器会记住位置、停靠状态和极简模式的左右方向。关键词和展开状态仅在当前页面保留。

## 安装

确认命令行可以运行 `pnpm`，再将这个仓库的版本安装到网页版配置中。

```sh
dsh plugin --profile web add github:KeS1Ke/dsh-conversation-navigator
```

重启 `dsh web`，打开已有对话，点击标题栏的 **导航**。试着跳到第一轮，再点击 **回到最新**。

## 常见问题

<details>
<summary><strong>明明记得关键词，为什么搜不到？</strong></summary>

先加载更早的消息。如果关键词只出现在命令输出里，改搜当时的提问，再展开工具步骤查看。

</details>

<details>
<summary><strong>升级 DSH 后为什么能搜索却无法跳转？</strong></summary>

定位依赖聊天视图的消息锚点。请先核对[兼容性说明](GUIDE.zh-CN.md)，再检查当前版本是否更改了锚点。

</details>

---

[界面截图](assets/modes) · [使用指南](GUIDE.zh-CN.md) · [上游项目](https://github.com/gjj-star/dsh-conversation-navigator) · [许可协议](LICENSE)

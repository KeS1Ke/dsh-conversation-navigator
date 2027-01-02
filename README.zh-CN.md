# DSH 会话导航

[英文版](README.md) · **简体中文**

在 DeepSeek Harness 网页版中按轮次浏览长对话。搜索提问和回复，点击条目跳到原文，滚动时自动高亮当前位置。

## 找回前面讨论过的内容

1. 点击面板左上角的搜索图标，输入关键词。搜索只匹配你的提问和助手的回复，跳过工具调用和命令输出。
2. 悬停查看完整问题，点击命中的条目跳到原文。展开右侧箭头可以查看这一轮的回复和工具步骤。
3. 如果目标内容还没载入，点击 **加载更早** 或 **加载全部**。查完后点击 **回到最新** 继续对话。

## 四种显示方式

| 模式 | 适用场景 |
| --- | --- |
| 显示轮次 | 按问题分组，逐轮回看讨论过程。 |
| 隐藏轮次 | 把每个步骤显示为一行，按徽标快速分辨类型。 |
| 极简靠右 | 只留下位置指示条，悬停时展开定位面板。 |
| 极简靠左 | 将指示条贴到会话区左边，给右侧其他面板留出空间。 |

显示或隐藏轮次时可拖动面板标题栏。位置和极简模式的停靠方向会在刷新后保留。

<details>
<summary>对比完整大纲和极简模式</summary>

<p>
  <img src="assets/modes/mode-main.png" width="205" alt="按轮次展开的会话大纲" />
  <img src="assets/modes/mode-minimal-expand.png" width="205" alt="悬停展开的极简导航" />
</p>

</details>

## 安装

确保命令行可以运行 `pnpm`，然后安装本仓库的插件。

```sh
dsh plugin --profile web add github:KeS1Ke/dsh-conversation-navigator
```

重启 `dsh web`，在会话标题栏点击 **导航**。可展开每轮的详细步骤，也可切换到极简模式。

[界面截图](assets/modes) · [使用指南](GUIDE.zh-CN.md) · [上游项目](https://github.com/gjj-star/dsh-conversation-navigator) · [许可协议](LICENSE)

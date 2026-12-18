# 云灵 ☁️  ·  Yunling

一朵戴着星星发夹的 Codex 桌宠。你在等结果时，它会托着脸想办法。等它想通了，就开心地蹦一下。

| 挥手打招呼 | 眨眼和跳跃 | 跟着鼠标看 |
| :---: | :---: | :---: |
| ![云灵挥手](preview/waving.gif) | ![云灵眨眼跳跃后落地](preview/idle-jump-idle.gif) | ![云灵朝十六个方向看](preview/look.gif) |

**[下载云灵安装包 ↓](https://github.com/yrha3/yunling-codex-pet/raw/refs/heads/main/yunling-codex-pet.zip)**　·　[查看全部动作](preview/all.gif)

## 安装到 Codex 桌面端

1. 下载上面的 ZIP，解压后找到 `xiaoduo` 文件夹。它包含 `pet.json` 和 `spritesheet.webp`。
2. 把整个 `xiaoduo` 文件夹放入 Codex 的 `pets` 目录。如果 `pets` 不存在，先创建它。若已有同名文件夹，请先备份。
3. 打开 Codex 设置，在 **Mini & Pets** 或 **Pets** 中找到自定义宠物，选择 **云灵**。如果列表没有刷新，重新打开 Codex 再查看。
4. 在 Codex 输入框里使用 `/pet` 可以唤醒或收起桌宠。

| 系统 | 安装后应能找到的文件 |
| --- | --- |
| Windows | `%USERPROFILE%\.codex\pets\xiaoduo\pet.json` |
| macOS / Linux | `~/.codex/pets/xiaoduo/pet.json` |

如果自定义了 `CODEX_HOME`，请使用该目录下的 `pets` 文件夹。云灵沿用最初的内部 ID `xiaoduo`。解压时注意避免多套一层同名目录。

## 动作与文件

云灵有 9 组动作，分别是待机、向右飘、向左飘、挥手、跳跃、沮丧、等待、思考和检查。另有 16 个注视方向和 1 个正面静止姿势。动作由 Codex 桌面端触发。

- [桌宠配置](xiaoduo/pet.json) 和 [透明精灵图](xiaoduo/spritesheet.webp) 与安装包内的两个文件一致，无需运行脚本。
- 精灵图采用 v2 格式，8 列 × 11 行，单帧 192 × 208 像素。
- 角色和动画原画使用 OpenAI 图像生成工具制作，经过逐帧检查、透明度校验和动作对齐。

<details>
<summary>校验下载的 ZIP</summary>

SHA-256

```text
4421c5137c9e176e83c333cc8ee1fa4b518de6cef48f382e1f78febf5c230cd0
```
</details>

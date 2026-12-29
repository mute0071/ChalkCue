# v1.0 发布说明

首个公开版本；发布标签 v1.0 对应程序版本 3.0.0。

## 内容

- 便携包 `ChalkCue同学_便携版_v1.0.zip`（约 204 MB，解压即用；GitHub 会将中文文件名显示为 `ChalkCue._._v1.0.zip`，即同一个文件）。
  - `app/` 程序本体（含 Whisper tiny 转写权重）
  - `demo/library/` 演示课库（4 段公开课样例：臺大开放式课程 ×3、Open Yale Courses ×1；另含 2 段合成语音模拟面试样例）
  - `启动ChalkCue.cmd` / `打开演示课库.cmd` 启动脚本

## 环境要求

- Windows 10/11（64 位）
- 问答、看图理解与出题需要 [Ollama](https://ollama.com) + 模型 `qwen3-vl:4b-instruct-q4_K_M`（约 4 GB，一次性下载，之后离线可用；模型默认安装在 C 盘）
  - 未安装问答模型时仍可浏览演示课库、回听样例音频、对新录音做转写，以及使用内置 RC 充电电路等交互实验

## 使用步骤

1. 从本页 Assets 下载 zip 并解压到任意目录（保持 `app` 与 `demo` 在同一层）。
2. 先双击 `打开演示课库.cmd` 体验内置演示课；需要个人课库时双击 `启动ChalkCue.cmd`。
3. 需要 AI 问答时安装 Ollama，执行 `ollama pull qwen3-vl:4b-instruct-q4_K_M`，或在软件「设置 → 本机 AI」中点击「下载模型」。
4. 零基础图文步骤见仓库根目录《ChalkCue同学_零基础使用教程.docx》，功能说明见 README.md。

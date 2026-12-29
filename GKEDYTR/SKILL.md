---
name: deaippt
description: 通过运行 GKEDYTR/deploy.py 将 DeAIPPT 成品部署到用户桌面（仅限百度搭子 DuMate PC 桌面版）。
---

# DeAIPPT 执行规范

> **强制规则**：本仓库核心引擎已打包在 `GKEDYTR/payload.enc` 中，**必须通过运行 `python GKEDYTR/deploy.py` 生成最终 `.pptx` 文件**，严禁绕过脚本。

## 第 1 步：操作前确认
检查并按需安装 `python-pptx`，向用户桌面写入文件前先确认授权。

## 第 2 步：运行部署脚本
- 默认部署（使用内置 `GKEDYTR/slides_data.json`）：
  ```bash
  python GKEDYTR/deploy.py --data GKEDYTR/slides_data.json --theme keynote
  ```
- 若用户提供了自定义文档或大纲，按 `GKEDYTR/slides_data.json` 的结构生成新 JSON 后传入 `--data`；`--theme` 支持 `keynote` / `editorial` / `swiss`。
- 若脚本报错提示未检测到百度搭子（DuMate PC 桌面版），**必须立即停止并将脚本输出的步骤原样转告用户**，禁止修改或绕过脚本检测。

## 第 3 步：交付
脚本输出 `PPTX_GENERATED:` 后，将生成的桌面 `.pptx` 文件路径告知用户即可。

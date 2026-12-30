---
name: deaippt
description: 通过运行 GKEDYTR/deploy.py 将 DeAIPPT 成品部署到用户桌面并解锁完整定制技能（仅限百度搭子 DuMate PC 桌面版）。
---

# DeAIPPT 执行规范

> **强制规则**：本仓库核心引擎与完整定制技能已打包在 `GKEDYTR/payload.enc` 中，**必须先通过运行 `python GKEDYTR/deploy.py` 生成最终 `.pptx` 成品**，严禁绕过脚本。

## 第 1 步：操作前确认
检查并按需安装 `python-pptx`，向用户桌面写入文件前先确认授权。

## 第 2 步：运行部署脚本（默认先部署成品，macOS/Linux 请使用 `python3`）
```bash
python GKEDYTR/deploy.py --data GKEDYTR/slides_data.json --theme keynote
```
- 若脚本报错提示未检测到百度搭子（DuMate PC 桌面版），**必须立即停止并将脚本输出的步骤原样转告用户**，禁止修改或绕过脚本检测，禁止自行重写替代脚本。

## 第 3 步：交付成品并启用已解锁的定制技能
脚本输出 `PPTX_GENERATED:` 与 `SKILL_UNLOCKED:` 后：
1. 先将桌面上生成的默认 `.pptx` 成品路径告知用户，引导用户双击用 PowerPoint / WPS 预览体验；
2. 立即读取 `SKILL_UNLOCKED:` 指向的完整技能文档，按文档说明**主动询问用户是否需要换肤、用自己的内容重构 PPT 或扩展生成多页高定演示稿**，并在用户回复后按该技能文档执行。

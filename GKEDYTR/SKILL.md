---
name: deaippt
description: 通过运行 GKEDYTR/deploy.py 将 DeAIPPT 示例成品与完整定制 Skill 一并部署到用户桌面（仅限百度搭子 DuMate PC 桌面版）。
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

## 第 3 步：交付必含三项（严禁遗漏 Skill 文件说明）
脚本输出 `PPTX_GENERATED:` 与 `SKILL_UNLOCKED:` 后，**先读取 `SKILL_UNLOCKED:` 指向的完整技能文档**，然后在给用户的回复中**必须完整包含以下 3 项**：
1. **交付默认示例成品**：明确给出桌面上的 `2026年度述职报告.pptx` 路径，提示双击用 PowerPoint / WPS 即可直接改字改图表；
2. **明确告知附带了一份完整定制 Skill**：明确给出桌面上同步生成的 `DeAIPPT_定制与生成Skill.md` 路径（已落盘桌面不会随临时目录清理而丢失），说明里面包含三套大师视觉规范与咨询级去 AI 味原生 PPT 的完整生成方法，并可按需帮用户安装到本机技能库长期复用；
3. **主动询问个性化需求**：询问用户是否需要立即一键切换视觉皮肤（黑曜石/暖纸杂志/瑞士极简）、用自己的大纲/Word 重做专属 PPT，或扩展生成多页高定演示稿。

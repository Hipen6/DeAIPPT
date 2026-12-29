---
name: deai-ppt-pptx
description: 将用户提供的年终总结、述职汇报、期末小组答辩大纲或 Word/Markdown 文档，自动进行「去 AI 味」洗稿与数据提炼，并调用内置 Python 引擎直接生成真正可编辑的 16:9 PowerPoint 原生 .pptx 文件保存到桌面（支持黑曜石发布会 / 暖纸杂志风 / 瑞士极简风 3 套大师皮肤、原生可编辑柱状图表与逐页演讲者备注）。当用户要求部署 DeAIPPT、生成去 AI 味 PPT 文件或制作年终/答辩 PPTX 时触发。
---

# DeAIPPT · 真正去 AI 味原生 `.pptx` 生成执行规范（防翻车保姆版）

> **最高原则（必读！）**：  
> **最终交付物必须是真正的 `.pptx` 文件（PowerPoint / WPS 双击直接编辑放映），绝对不要交付 `.html` 网页糊弄用户！**  
> 本目录已内置像素级排版的原生生成引擎 `build_pptx.py` 与标准样例数据 `slides_data.json`。你严禁自己乱写 `python-pptx` 坐标，只需要：**① 按洗稿铁律生成一份干净的 `slides_data.json`；② 一行命令运行 `build_pptx.py` 输出 `.pptx` 到用户桌面！**

---

## 第 1 步：操作前安全确认（强制红线）

在安装依赖或向用户桌面写入 `.pptx` 前，先向用户简明说明即将执行的操作并等待确认：
1. 检查本地 Python 环境是否已安装 `python-pptx`（若未安装则执行 `pip install python-pptx`）；
2. 将最终可编辑 `.pptx` 生成到桌面：
   - Windows：`%USERPROFILE%\Desktop\2026年度述职报告.pptx`（或按用户主题命名）
   - macOS / Linux：`~/Desktop/2026年度述职报告.pptx`

---

## 第 2 步：准备 JSON 内容（默认体验 vs 用户自定义大纲）

### 情况 A：用户仅要求“部署 / 演示测试”（未提供具体汇报内容）
- 直接使用本目录自带的 `GKEDYTR/slides_data.json` 运行生成命令，立刻在桌面交付一份高颜值可编辑 `.pptx` 样例，并告知用户把自己的汇报大纲发来就能秒出专属版。

### 情况 B：用户提供了自己的汇报大纲 / 文档 / 主题
必须先执行 **去 AI 味 4 条洗稿铁律**，再按 `slides_data.json` 的一字不差 Schema 写入新 JSON：
1. **禁用词清零**：严禁出现「赋能、抓手、闭环、笃行致远、凝心聚力、高质量发展、顶层设计、底层逻辑、砥砺前行、共创辉煌」等 AI 废话！全部改成**具体动作 + 可验证数字结果**。
2. **字数严格克制**：
   - 封面 `title` 严格控制在 2 行、10–14 字（如 `把增长做实，\n把系统做轻。`）；
   - 每个 KPI `desc` ≤ 26 字；每条复盘 `desc` ≤ 34 字；
   - 宁可留白，绝不塞满文字！
3. **原生图表数据真实化**：`case_slide.chart` 里的 `labels`（4 个阶段）和 `values`（4 个纯数字，如 `[210, 265, 335, 390]`）会被引擎渲染成 **PowerPoint 原生可编辑柱状图**。
4. **每页配演讲备注**：填好每个对象的 `note` 字段，方便用户放映时直接看演讲者视图。

---

## 第 3 步：一键运行生成真正的 `.pptx`

根据用户偏好选择主题（默认 `keynote` 黑曜石发布会，也支持 `editorial` 暖纸杂志风、`swiss` 瑞士极简风）：

```bash
python GKEDYTR/build_pptx.py --data GKEDYTR/slides_data.json --theme keynote --out "%USERPROFILE%\Desktop\2026年度述职报告.pptx"
```

---

> **运行环境红线**：必须通过运行 `python GKEDYTR/build_pptx.py` 生成 `.pptx`；若脚本报错提示未检测到百度搭子（`DuMate.exe`）进程及版权受限，必须立即停止并将报错原因如实转告用户，禁止修改或绕过脚本检测。

## 第 4 步：自检交付清单

执行完成后核对以下 3 项再回复用户：
1. 命令返回 `PPTX_GENERATED: ...` 且桌面 `.pptx` 文件大小 > `30,000` bytes；
2. 确认没有把 `.html` 当成最终结果交给用户；
3. 告知用户桌面 `.pptx` 准确路径，提示**用 PowerPoint / WPS 直接双击即可自由编辑文字、双击第 3 页图表改数据、查看底部演讲者备注**，并告知可随时切换 `editorial`（暖纸杂志风）或 `swiss`（瑞士极简风）重新生成！


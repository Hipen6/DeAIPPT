# DeAIPPT · 彻底去 AI 味原生 `.pptx` 发布会演示稿 Skill


> 专为职场年终述职、大学生期末答辩与桌面 AI 智能体（百度搭子 DuMate 电脑端）打造的开源 `.pptx` 生成技能包。  
> **拒绝一眼假的“蓝紫渐变 + 6 个圆角框 + 赋能抓手闭环”，直接输出 PowerPoint / WPS 双击即可编辑的 16:9 原生 `.pptx` 成品文件（带原生可编辑图表与逐页演讲备注）。**

![License](https://img.shields.io/badge/License-All%20Rights%20Reserved-red.svg)
![Output](https://img.shields.io/badge/Output-Native%20.pptx-orange.svg)
![Zero AI Slop](https://img.shields.io/badge/Design-Zero%20AI%20Slop-red.svg)

---

## 核心亮点

- **真正可编辑的 `.pptx` 文件**：不是静态图片也不是网页，PowerPoint / WPS / Keynote 直接打开就能改文字、双击改图表数据、看演讲者备注。
- **3 套大师级锁定皮肤一键切换**：
  - `keynote`（黑曜石发布会）：深邃纯黑 + 暗金发丝线 + 大厂 VP 发布会气场；
  - `editorial`（暖纸杂志风）：《Monocle》暖纸底色 + 宋体大字报 + 朱砂红锚点；
  - `swiss`（瑞士极简风）：纯白建筑网格 + 克莱因蓝高亮。
- **内置反 AI 味洗稿铁律**：自动清洗“赋能/抓手/闭环/笃行致远”等 AI 套话，强制提炼硬核量化指标与真实复盘。

---

## 快速使用（仅限百度搭子 PC 桌面版）

请务必下载并打开 **百度搭子（DuMate）PC 桌面端**（⚠️ **不能使用网页版**，前往 [https://dumate.baidu.com/](https://dumate.baidu.com/) 点击页面左上角即可下载 PC 桌面端），登录后发送以下指令即可一键生成原生 `.pptx` 到桌面：

```text
搭子你好，帮我把GitHub的 Hipen6/DeAIPPT/GKEDYTR 部署到桌面
```

> 安全说明：AI 智能体在安装依赖或写入桌面文件前会先弹窗向用户确认，不会未经授权直接操控电脑。

---

## 目录结构

```text
DeAIPPT/
├── README.md                 # 项目说明
├── LICENSE                   # 版权声明（All Rights Reserved）
└── GKEDYTR/
    ├── SKILL.md              # 防翻车执行规范与反 AI 味洗稿铁律
    ├── deploy.py             # 一键部署与定制脚本
    ├── payload.enc           # 原生 .pptx 版式生成引擎资源包
    └── slides_data.json      # 标准结构化数据样例
```

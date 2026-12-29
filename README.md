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

## 快速使用（AI 桌面智能体一键部署）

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
    ├── deploy.py             # 纯标准库离线部署脚本（明文开源可审计）
    ├── payload.enc           # 版权保护加密的原生 .pptx 版式生成引擎
    └── slides_data.json      # 标准结构化数据样例
```

---

## 安全与加密说明

- **100% 纯本地离线，零联网零收集**：`deploy.py` 不发起任何网络请求、不上传任何数据、不修改系统注册表或环境变量，唯一写操作是在用户桌面生成标准的 PowerPoint / WPS `.pptx` 演示文稿。
- **为什么对 `payload.enc` 加密？**：为保护作者原创排版引擎版权并限定在【百度搭子（DuMate）电脑端】运行，引擎采用标准 256 位认证加密（SHA256-CTR + HMAC-SHA256）。解密密钥仅在本地通过读取正版百度搭子客户端的公开只读图标与官方代码签名指纹实时派生，**绝不读取任何用户隐私、账号凭据或聊天记录**。
- **生成结果完全标准透明**：部署完成后，桌面生成的 `2026年度述职报告.pptx` 为标准 Office Open XML 演示文稿，无任何宏代码（非 `.pptm`），可直接在 PowerPoint / WPS / Keynote 中安全编辑。
- **未安装百度搭子？**：前往百度搭子官网 [https://dumate.baidu.com/](https://dumate.baidu.com/) 点击页面左上角下载 PC 桌面端，安装登录后发送上方指令即可。

# EmbedPilot

**基于 EDA 的 AI 辅助嵌入式开发工具**

*AI-assisted Embedded Development Tool Based on EDA*

## 1. 项目简介

EmbedPilot 是一个面向嵌入式开发的 AI 辅助工具，旨在通过读取嘉立创 EDA（JLCEDA）工程中的硬件设计数据，将硬件电路设计与嵌入式软件开发连接起来。

传统嵌入式开发过程中，开发者通常需要手动查看原理图、确认 MCU 引脚连接、查询外设配置，再编写对应的嵌入式 C 代码。

EmbedPilot 希望利用 Python、EDA 工程解析技术和大语言模型，实现硬件连接信息提取、MCU 引脚映射、AI 辅助代码生成以及硬件与软件配置一致性检查。

项目以 STM32 系列 MCU 为主要开发方向，首个目标芯片为 STM32F103C8T6。

## 2. 项目目标

EmbedPilot 希望实现以下功能：

- **EDA 工程读取：** 获取嘉立创 EDA 工程中的原理图数据。
- **硬件信息解析：** 提取 MCU、外围器件及网络连接信息。
- **MCU 引脚映射：** 建立物理引脚、GPIO 和外围器件之间的结构化映射关系。
- **AI 辅助代码生成：** 根据真实硬件连接和用户需求，辅助生成 STM32 嵌入式 C 代码。
- **软硬件一致性检查：** 检查生成代码中的引脚配置是否与实际硬件连接相符。
- **编译验证：** 结合 Keil MDK 对生成代码进行编译验证。

## 3. 系统工作流程

```text
       嘉立创 EDA
            |
            v
      EDA 工程数据读取
            |
            v
       网表解析
            |
            v
      MCU 引脚映射
            |
            v
       JSON 硬件数据
            |
            v
        DeepSeek AI
            |
            v
      STM32 代码生成
            |
            v
     硬件一致性检查
            |
            v
       Keil 编译验证
```

## 4. 技术栈

| 技术 | 用途 |
|---|---|
| Python | 核心程序开发、网表解析和数据处理 |
| 嘉立创 EDA 专业版 | 硬件原理图设计及工程数据来源 |
| EDA CLI / API | EDA 工程交互与数据提取 |
| GitHub Copilot | AI 辅助项目开发 |
| DeepSeek API | 硬件理解及辅助代码生成 |
| STM32 | 目标嵌入式 MCU 平台 |
| Keil MDK | C 代码编译与验证 |
| VS Code | 项目开发环境 |

## 5. 项目目录

```text
EmbedPilot/
│
├── .github/
│   ├── copilot-instructions.md
│   └── skills/
│       ├── embedpilot-core/
│       │   └── SKILL.md
│       └── jlc-eda/
│           └── SKILL.md
│
├── data/                  # 硬件设计数据
│   ├── 网表文件
│   └── mcu_pinmap.json
│
├── src/
│   ├── eda/               # EDA 数据读取
│   ├── hardware/          # 硬件数据解析
│   ├── ai/                # AI 接口
│   ├── codegen/           # 代码生成
│   └── checker/           # 硬件一致性检查
│
├── output/                # 生成结果
│
├── README.md
└── .gitignore
```

## 6. 开发进度

项目目前处于 MVP 原型开发阶段。

| 开发模块 | 当前进度 |
|---|---|
| 项目基础结构 | 已建立 |
| GitHub Copilot Skill | 已建立 |
| 嘉立创 EDA CLI 基础调用 | 初步实现 |
| 网表解析 | 初步实现，待完善 |
| MCU 引脚映射 | 已有 ESP32-S3 测试数据，待迁移至 STM32 |
| DeepSeek API | 已有初步调用代码，待验证 |
| STM32 代码生成 | 待适配 |
| 硬件一致性检查 | 待完善 |
| Keil 编译验证 | 待实现 |

## 7. 开发计划

项目按照以下阶段逐步开发：

- [ ] 完成 STM32F103C8T6 硬件数据适配。
- [ ] 实现嘉立创 EDA 工程数据自动读取。
- [ ] 完善网表解析及 MCU 引脚映射。
- [ ] 建立标准化硬件 JSON 数据结构。
- [ ] 完善 DeepSeek AI 硬件辅助分析。
- [ ] 实现 STM32 C 代码生成。
- [ ] 实现硬件与软件配置一致性检查。
- [ ] 接入 Keil 编译验证。
- [ ] 完成端到端 MVP 演示。

## 8. 开发环境

- 操作系统：Windows
- Python：3.14
- IDE：Visual Studio Code
- EDA：嘉立创 EDA 专业版
- AI 开发辅助：GitHub Copilot
- AI 模型接口：DeepSeek API
- 目标 MCU：STM32F103C8T6

## 9. 开发原则

1. 硬件信息必须来源于真实 EDA 工程，不得凭空生成引脚连接。
2. 区分实际解析的硬件数据与 AI 生成的建议。
3. 生成代码应尽可能与真实硬件连接保持一致。
4. 采用模块化设计，逐步实现和验证各项功能。
5. 保护 API Key，不将敏感配置提交至公开仓库。

## 10. 项目定位

EmbedPilot 不是通用 AI 聊天工具，也不是自动 PCB 设计软件，更不是 Keil 或嘉立创 EDA 的替代品。

它希望成为连接硬件设计与嵌入式软件开发的智能辅助工具，让 AI 能够基于真实电路理解硬件，并辅助开发者完成更准确的嵌入式软件开发。

---

**Project:** EmbedPilot  
**Development Status:** MVP / In Progress  
**Target Platform:** STM32  
**First Target MCU:** STM32F103C8T6

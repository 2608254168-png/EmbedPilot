# EmbedPilot

**基于 EDA 的 AI 辅助嵌入式开发工具**

*AI-assisted Embedded Development Tool Based on EDA*

## 1. 项目简介

EmbedPilot 是一个面向嵌入式开发的 AI 辅助工具，旨在通过读取嘉立创 EDA（JLCEDA）工程中的硬件设计数据，将硬件电路设计与嵌入式软件开发连接起来。

传统嵌入式开发过程中，开发者通常需要手动查看原理图、确认 MCU 引脚连接、查询外设配置，再编写对应的嵌入式 C 代码。

EmbedPilot 希望利用 Python、EDA 工程解析技术和大语言模型，实现硬件连接信息提取、MCU 引脚映射、AI 辅助代码生成以及硬件与软件配置一致性检查。

项目采用模块化设计，支持不同 MCU 平台的扩展，首批开发目标包括 STM32 和 ESP32 系列芯片。

## 2. 项目目标

EmbedPilot 主要实现以下功能：

- **EDA 工程读取：** 获取嘉立创 EDA 工程中的原理图及硬件设计数据。
- **硬件信息解析：** 提取 MCU 型号、外围器件及网络连接信息。
- **MCU 引脚映射：** 建立物理引脚、GPIO 和外围器件之间的结构化映射关系。
- **AI 辅助代码生成：** 根据真实硬件连接和用户需求，辅助生成对应 MCU 平台的嵌入式代码。
- **软硬件一致性检查：** 检查生成代码中的引脚配置是否与实际硬件连接相符。
- **多平台支持：** 根据不同 MCU 型号选择对应的开发框架和代码生成规则。
- **编译验证：** 结合对应开发工具链对生成代码进行编译验证。

## 3. 系统工作流程

```text
          嘉立创 EDA
               |
               v
         EDA 工程读取
               |
               v
           网表解析
               |
               v
         MCU 型号识别
               |
               v
          引脚映射
               |
               v
        标准化硬件 JSON
               |
               v
          DeepSeek AI
               |
               v
         目标平台识别
               |
          +----+----+
          |         |
          v         v
        STM32      ESP32
          |         |
          v         v
       C 代码生成  C/C++ 代码生成
          |         |
          +----+----+
               |
               v
        硬件一致性检查
               |
               v
          编译验证
               |
               v
          输出代码
```

## 4. 支持的硬件平台

| 平台 | 目标芯片 | 开发框架 |
|---|---|---|
| STM32 | STM32F103C8T6 | STM32 标准外设库 / 后续扩展 HAL |
| ESP32 | ESP32 系列 | ESP-IDF / Arduino |

以上为项目规划的目标支持范围，具体芯片和框架的实际支持程度以开发进度为准。

## 5. 技术栈

| 技术 | 用途 |
|---|---|
| Python | 核心程序开发、网表解析和数据处理 |
| 嘉立创 EDA 专业版 | 硬件原理图设计及工程数据来源 |
| EDA CLI / API | EDA 工程交互与数据提取 |
| GitHub Copilot | AI 辅助项目开发 |
| DeepSeek API | 硬件理解及辅助代码生成 |
| STM32 | 嵌入式开发平台 |
| ESP32 | 嵌入式开发平台 |
| Keil MDK | STM32 代码编译验证 |
| ESP-IDF | ESP32 开发与编译 |
| VS Code | 项目开发环境 |

## 6. 项目目录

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
├── data/
│   ├── mcu_pinmap.json
│   └── netlists/
│
├── src/
│   ├── eda/               # EDA 数据读取
│   ├── hardware/          # 硬件数据解析
│   ├── ai/                # AI 接口
│   ├── codegen/           # 多平台代码生成
│   └── checker/           # 硬件一致性检查
│
├── output/                # 生成结果
│
├── README.md
└── .gitignore
```

## 7. 开发进度

项目目前处于 MVP 原型开发阶段。

| 开发模块 | 当前进度 |
|---|---|
| 项目基础结构 | 已建立 |
| GitHub Copilot Skill | 已建立 |
| 嘉立创 EDA CLI 基础调用 | 初步实现 |
| 网表解析 | 初步实现 |
| MCU 引脚映射 | 已有 ESP32-S3 测试数据 |
| DeepSeek API | 已有初步调用代码，待验证 |
| ESP32 代码生成 | 已有初步代码，待完善 |
| STM32 硬件适配 | 开发中 |
| 多平台代码生成 | 待完善 |
| 硬件一致性检查 | 待完善 |
| 编译验证 | 待实现 |

## 8. 开发计划

- [ ] 完善嘉立创 EDA 工程数据自动读取。
- [ ] 建立统一的网表解析与硬件数据结构。
- [ ] 实现不同 MCU 型号的自动识别。
- [ ] 完善 STM32F103C8T6 硬件适配。
- [ ] 完善 ESP32 系列硬件适配。
- [ ] 建立多平台代码生成模块。
- [ ] 完善 DeepSeek AI 硬件辅助分析。
- [ ] 实现软硬件一致性检查。
- [ ] 接入 Keil 和 ESP-IDF 编译验证。
- [ ] 完成端到端 MVP 演示。

## 9. 开发环境

- 操作系统：Windows
- Python：3.14
- IDE：Visual Studio Code
- EDA：嘉立创 EDA 专业版
- AI 开发辅助：GitHub Copilot
- AI 模型接口：DeepSeek API
- 目标平台：STM32、ESP32

## 10. 开发原则

1. 硬件信息必须来源于真实 EDA 工程，不得凭空生成引脚连接。
2. 采用统一的硬件数据结构，支持不同 MCU 平台。
3. 根据实际 MCU 型号选择对应的代码生成规则。
4. 区分真实硬件数据与 AI 生成的建议。
5. 生成代码应尽可能与实际硬件连接保持一致。
6. 采用模块化设计，方便后续增加新的 MCU 平台。
7. 保护 API Key，不将敏感配置提交至公开仓库。

## 11. 项目定位

EmbedPilot 不是通用 AI 聊天工具，也不是自动 PCB 设计软件，更不是 Keil 或嘉立创 EDA 的替代品。

它希望成为连接 EDA 硬件设计与嵌入式软件开发的智能辅助工具，让 AI 能够基于真实电路理解硬件，并辅助开发者完成跨 MCU 平台的嵌入式软件开发。

---

**Project:** EmbedPilot  
**Development Status:** MVP / In Progress  
**Target Platforms:** STM32 / ESP32  
**EDA Platform:** JLCEDA  
**AI Model:** DeepSeek

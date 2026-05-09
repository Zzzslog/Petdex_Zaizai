# 🐱 Petdex Zaizai - 桌面小宠项目

## 项目介绍

**Zaizai（崽崽）** 是一只可爱的桌面宠物，是一只圆形的金色猫咪，拥有大眼睛和黑色尖端的尾巴。本项目包含了这只宠物的完整动画资产和配置文件。

## 📦 项目结构

```
.
├── assets/                          # 资产文件
│   └── zaizai-base-draft.png       # 宠物基础草稿图
│
├── pets/                            # 宠物配置
│   └── zaizai/
│       ├── pet.json                 # 宠物配置文件（ID、名称、描述、spritesheet路径）
│       └── spritesheet.webp         # 动画Spritesheet（WebP格式）
│
├── runs/                            # 项目生成记录和资源
│   └── zaizai/
│       ├── decoded/                 # 解码的原始动画行
│       │   ├── base.png
│       │   ├── idle.png             # 待命动画
│       │   ├── running.png          # 跑步动画
│       │   ├── running-left.png     # 向左跑动画
│       │   ├── running-right.png    # 向右跑动画
│       │   ├── jumping.png          # 跳跃动画
│       │   ├── waving.png           # 挥手动画
│       │   ├── waiting.png          # 等待动画
│       │   ├── review.png           # 审查动画
│       │   └── failed.png           # 失败动画
│       │
│       ├── frames/                  # 提取的动画帧
│       │   ├── frames-manifest.json # 帧清单
│       │   ├── idle/                # 待命帧 (6帧)
│       │   ├── running/             # 跑步帧 (6帧)
│       │   ├── running-left/        # 向左跑帧 (8帧)
│       │   ├── running-right/       # 向右跑帧 (8帧)
│       │   ├── jumping/             # 跳跃帧 (5帧)
│       │   ├── waving/              # 挥手帧 (4帧)
│       │   ├── waiting/             # 等待帧 (6帧)
│       │   ├── review/              # 审查帧 (6帧)
│       │   └── failed/              # 失败帧 (8帧)
│       │
│       ├── final/                   # 最终输出
│       │   ├── spritesheet.png      # 最终Spritesheet (PNG)
│       │   ├── spritesheet.webp     # 最终Spritesheet (WebP)
│       │   └── validation.json      # 验证信息
│       │
│       ├── prompts/                 # 动画生成提示词
│       │   ├── base-pet.md          # 基础宠物描述
│       │   └── rows/                # 各动作的提示词
│       │       ├── idle.md
│       │       ├── running.md
│       │       ├── running-left.md
│       │       ├── running-right.md
│       │       ├── jumping.md
│       │       ├── waving.md
│       │       ├── waiting.md
│       │       ├── review.md
│       │       └── failed.md
│       │
│       ├── qa/                      # 质量保证文件
│       │   ├── contact-sheet.png    # QA联系表（所有帧预览）
│       │   ├── review.json          # 审查结果
│       │   ├── run-summary.json     # 运行总结
│       │   └── videos/              # 预览视频
│       │
│       ├── references/              # 参考资料
│       │   ├── canonical-base.png   # 规范基础图
│       │   ├── reference-01.png     # 参考图像1
│       │   └── layout-guides/       # 布局指南（每个动作一个）
│       │
│       ├── imagegen-jobs.json       # 图像生成任务配置
│       └── pet_request.json         # 宠物请求配置
│
├── use-python.ps1                   # Python使用脚本
├── zaizai-petdex.zip                # 项目压缩包
└── README.md                         # 本文件
```

## 🎨 动画列表

Zaizai 拥有以下9种动画状态：

| 动画名称 | 帧数 | 描述 |
|---------|------|------|
| **idle** | 6帧 | 待命状态，宠物的基础动画 |
| **running** | 6帧 | 直线跑步动画 |
| **running-left** | 8帧 | 向左跑动的动画 |
| **running-right** | 8帧 | 向右跑动的动画 |
| **jumping** | 5帧 | 跳跃动画 |
| **waving** | 4帧 | 挥手/问候动画 |
| **waiting** | 6帧 | 等待状态动画 |
| **review** | 6帧 | 审查/思考状态 |
| **failed** | 8帧 | 失败/受挫状态 |

## 📋 文件说明

### 核心文件

- **pet.json** - 宠物元数据配置
  ```json
  {
    "id": "zaizai",
    "displayName": "Zaizai",
    "description": "崽崽, a round golden cat desktop pet with big eyes and a black-tipped tail.",
    "spritesheetPath": "spritesheet.webp"
  }
  ```

- **spritesheet.webp** - 包含所有动画帧的单一Spritesheet图像（WebP格式，优化大小）

- **frames-manifest.json** - 描述Spritesheet中每个帧的位置和时序信息

### 提示词文件

`prompts/` 目录包含用于生成或改进宠物动画的AI提示词：

- `base-pet.md` - 宠物的基础特征描述
- `rows/*.md` - 每个动作的详细提示词

### 质量保证

`qa/` 目录包含审查和验证文件：

- `contact-sheet.png` - 所有帧的合成预览
- `review.json` - 审查反馈
- `run-summary.json` - 生成过程的总结
- `videos/` - 动画预览视频

## 🛠️ 使用方式

### 项目文件用途

1. **集成到应用** - 使用 `pets/zaizai/` 中的文件
   - 将 `pet.json` 和 `spritesheet.webp` 集成到你的应用中
   - 根据 `pet.json` 中的 `spritesheetPath` 加载对应的Spritesheet

2. **修改/更新宠物** - 使用 `runs/zaizai/` 中的资源
   - 使用 `prompts/` 中的提示词指导新的生成
   - 参考 `references/` 中的布局和参考图像
   - 查看 `qa/` 中的审查结果确保质量

3. **重新生成** - 使用配置文件
   - `imagegen-jobs.json` 包含图像生成任务
   - `pet_request.json` 包含宠物请求参数

## 📐 技术规格

- **Spritesheet 格式** - WebP（高效压缩）+ PNG（备份）
- **每行行为** - 8×9 Atlas格式（8列 × 9行，包含1个空行用于透明）
- **动画帧** - 每个动作的帧存储在单独的目录中
- **文件大小** - WebP格式优化，用于最小化加载时间

## 📝 项目配置

### imagegen-jobs.json

包含所有图像生成任务的配置，包括：
- 动画类型和参数
- 生成指令
- 输出配置

### pet_request.json

宠物请求的详细配置，包括：
- 宠物特征
- 生成参数
- 目标规格

## 🚀 快速开始

1. **查看宠物** - 打开 `qa/contact-sheet.png` 查看所有动画帧的预览
2. **集成** - 将 `pets/zaizai/` 复制到你的项目中
3. **加载** - 使用 `pet.json` 的配置加载宠物资源

## 📦 导出和部署

项目包含一个 `zaizai-petdex.zip` 压缩包，可用于：
- 项目备份
- 快速分发
- 版本控制

## 🎯 项目特点

✨ **完整的动画库** - 9种不同的动作状态
✨ **高质量的Spritesheet** - 优化的WebP格式
✨ **详细的文档** - 完整的提示词和参考资料
✨ **QA验证** - 包含审查和验证文件
✨ **易于集成** - 标准化的pet.json配置

## 📧 关于本项目

这是一个完整的Codex兼容的桌面宠物项目，包含了从概念到最终资产的所有文件。

---

**项目创建日期**: 2026年5月
**宠物名称**: Zaizai（崽崽）
**类型**: 桌面宠物 / 动画资产包

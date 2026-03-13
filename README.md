# jiekou-multimodal-skill

接口AI 多模态能力 Skill，支持文生图、文生视频、TTS 等功能。

适配 OpenClaw、Claude Code、Cursor、Gemini CLI 等主流 Agent。

## 快速开始（30秒）

### 1. 安装 Skill

```bash
npx skills add jiekouai/jiekou-multimodal-skill --skill jiekou-multimodal -y -g
```

### 2. 配置 API Key

```bash
mkdir -p ~/.jiekou && echo '{"api_key": "你的Key"}' > ~/.jiekou/config.json
```

> 获取 Key：https://jiekou.ai/settings/key-management

### 3. 重启 Agent

```bash
# OpenClaw
pkill -HUP -f "openclaw-gateway"

# 其他 Agent 请手动重启
```

### 4. 开始使用

直接对话即可：

```
生成一张可爱的猫咪图片
```

## 支持的功能

| 说 | 效果 |
|-----|------|
| "生成一张猫咪图片" | 文生图 |
| "把这张图转成油画风格" | 图片编辑 |
| "生成一段海浪视频" | 文生视频 |
| "让这张图动起来" | 图生视频 |
| "把这段话转成语音：你好" | TTS |
| "快点生成一张风景图" | 使用快速模型 |

## 默认模型

| 功能 | 默认模型 | 快速模型 |
|------|----------|----------|
| 文生图 | Gemini 3.1 Flash | Seedream 5.0 Lite |
| 图片编辑 | Gemini 3.1 Flash | - |
| 文生视频 | Veo 3.1 | Hailuo 2.3 |
| 图生视频 | Veo 3.1 | Hailuo 2.3 |
| TTS | MiniMax Speech 2.6 | - |

> 说"快点"、"加速"、"着急"会自动切换到快速模型

## 配置方式

支持三种配置方式（按优先级）：

1. **配置文件**（推荐）：`~/.jiekou/config.json`
2. **环境变量**：`export JIEKOU_API_KEY="你的Key"`
3. **直接传参**：在消息中带上 Key

## 目录结构

```
skills/
└── jiekou-multimodal/
    ├── SKILL.md              # Skill 定义
    ├── agents/
    │   └── openclaw.yaml     # Agent 配置
    └── references/
        ├── api-reference.md  # API 参考
        ├── examples.md       # 使用示例
        └── test-cases.md     # 测试用例
```

## 链接

- 官网：https://jiekou.ai
- 定价：https://jiekou.ai/pricing
- 获取 Key：https://jiekou.ai/settings/key-management
- API 文档：https://docs.jiekou.ai

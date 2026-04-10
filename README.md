# Seedance AI 视频生成 Skill

[![ClawHub](https://img.shields.io/badge/ClawHub-jancong--seedance--video--gen-blue)](https://clawhub.com/jancong-seedance-video-gen)
[![skills.sh](https://img.shields.io/badge/skills.sh-JanCong%2Fseedance--video--gen--skill-green)](https://skills.sh)

使用火山引擎方舟平台的 **Seedance 2.0** 系列 AI 模型生成高质量视频的 Agent Skill。

## 功能特性

- 🎬 **文生视频**: 通过文本描述生成高质量视频
- 🖼️ **图生视频**: 支持参考图片输入（首帧/首尾帧）
- 🎥 **视频参考**: 参考已有视频的运镜/构图风格
- 🔊 **音频参考**: 支持背景音乐/音效参考
- ⚡ **多模型支持**: 标准版（高质量）和快速版（高速度）

## 安装

### 通过 skills.sh (推荐)

```bash
npx skills add JanCong/seedance-video-gen-skill
```

### 通过 ClawHub

```bash
npx clawhub install jancong-seedance-video-gen --workdir ~ --dir .workbuddy/skills
```

### 手动安装

将 `seedance-video-gen` 文件夹复制到你的 Agent skills 目录：

```bash
cp -r seedance-video-gen ~/.workbuddy/skills/
```

## 环境要求

| 环境变量 | 说明 |
|---------|------|
| `ARK_API_KEY` | 方舟平台 API Key（必填） |
| `ARK_API_URL` | 方舟 API 地址（可选，默认 `https://ark.cn-beijing.volces.com`） |

## 使用示例

```bash
# 文生视频
python3 scripts/generate_video.py \
  --model doubao-seedance-2-0-fast-260128 \
  --prompt "一只猫在草地上奔跑，阳光明媚，电影感" \
  --ratio 16:9 \
  --duration 10

# 图生视频
python3 scripts/generate_video.py \
  --model doubao-seedance-2-0-260128 \
  --prompt "让这张图片中的人物微笑并挥手" \
  --image-url "https://example.com/photo.jpg" \
  --ratio 9:16 \
  --duration 8

# 查询任务状态
python3 scripts/query_task.py <task_id>
```

## 支持的模型

| 模型 ID | 特点 | 适用场景 |
|---------|------|---------|
| `doubao-seedance-2-0-260128` | 标准版，质量更高 | 高质量商业视频、精细画面 |
| `doubao-seedance-2-0-fast-260128` | 快速版，速度更快 | 快速预览、批量测试 |

## 文件结构

```
seedance-video-gen/
├── SKILL.md              # Skill 定义文件
├── README.md             # 项目说明
├── references/
│   ├── api_reference.md  # API 详细参考
│   └── prompt_guide.md   # 提示词撰写指南
└── scripts/
    ├── generate_video.py # 提交生成任务
    ├── query_task.py     # 查询任务状态
    └── download_video.py # 下载生成的视频
```

## 许可证

MIT License

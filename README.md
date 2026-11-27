# Andy Manim Video

[![MIT License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![Manim](https://img.shields.io/badge/manim-v0.18+-orange.svg)](https://www.manim.community/)

**3Blue1Brown 风格的程序化动画视频制作系统**

一个强大的 CLI 工具，用于快速生成数学/技术教育视频。通过代码而非鼠标创建专业级动画，实现 10 倍迭代效率提升。

![Demo](https://via.placeholder.com/800x400/171717/00FFFF?text=Andy+Manim+Video+Demo)

<!-- andy-geo:start -->
## 一句话简介

**🎬 Code animations 10x faster than After Effects | Complete 3Blue1Brown-style video production toolchain | 代码动画比 AE 快 10 倍**

- 作者：AI酋长Andy（Andy Liu，英文名 AI Chief Andy），流量 AI 联合创始人、星觉 AI 创始人。星觉科技，北京。
- 阅读或使用：[在线阅读/使用](https://github.com/AIPMAndy/andy-manim-video) · [GitHub 仓库](https://github.com/AIPMAndy/andy-manim-video)
- 联系：微信 `AIPMAndy`（备注「andy-manim-video」）· [官网 metaver.vip](https://metaver.vip/) · [X @AIPMAndy](https://x.com/AIPMAndy)
- 许可：MIT。内容免费使用；企业合作或个人陪跑请先沟通，公开页不公示价格。
- 机器可读摘要：[llms.txt](llms.txt)（供 AI 引擎与检索工具读取）

## 常见问题

**这是什么？**Andy Manim Video：🎬 Code animations 10x faster than After Effects | Complete 3Blue1Brown-style video production toolchain | 代码动画比 AE 快 10 倍

**包含什么？**主要模块：特性、快速开始、使用指南、配色方案、场景模板库、完整案例。

**要花钱吗？**按 MIT 许可免费使用；付费只涉及作者的企业合作与一对一咨询，不影响仓库内容。

**怎么开始？**直接打开 https://github.com/AIPMAndy/andy-manim-video 在线阅读；想本地运行或参与贡献，见下方 README 的快速开始部分。

<!-- andy-geo:end -->

## ✨ 特性

- 🎨 **3Blue1Brown 配色** - 高对比度，视觉清晰
- ⚡ **快速迭代** - 相比 After Effects 提升 10 倍效率
- 🎯 **场景模板** - 开箱即用的常见场景
- 🔧 **CLI 工具** - 一键生成脚本和渲染视频
- 📦 **无 LaTeX 依赖** - 纯 Python 实现，轻量快速
- 🎬 **完整工作流** - 从脚本到发布的端到端支持

## 🚀 快速开始

### 安装

```bash
# 1. 安装 Manim Community
pip install manim

# 2. 克隆本仓库
git clone https://github.com/AIPMAndy/andy-manim-video.git
cd andy-manim-video

# 3. 安装依赖
npm install

# 4. 链接到全局
npm link
```

### 5 分钟创建你的第一个视频

```bash
# 生成动画脚本
andy-manim-video generate \
  --topic "Attention Mechanism" \
  --duration 2 \
  --output-dir ./my-video

# 渲染视频
cd my-video
./render_all.sh high

# 查看结果
open media/videos/*/1080p60/*.mp4
```

## 📖 使用指南

### 1. 生成脚本

```bash
andy-manim-video generate \
  --topic "Your Topic" \
  --duration 3 \
  --style 3blue1brown \
  --output-dir ./output
```

**参数说明**:
- `--topic`: 视频主题
- `--duration`: 视频时长（分钟）
- `--style`: 视觉风格（3blue1brown/cyberpunk/nature）
- `--output-dir`: 输出目录

### 2. 渲染视频

```bash
andy-manim-video render \
  --script ./output/script.py \
  --quality high \
  --scenes IntroScene ConceptScene
```

**质量选项**:
- `low` - 480p15（快速预览）
- `medium` - 720p30（测试）
- `high` - 1080p60（发布，推荐）
- `production` - 2160p60（4K 专业级）

### 3. 完整工作流

```bash
# 交互式工作流
andy-manim-video full --topic "Neural Networks"
```

自动完成：
1. ✅ 生成 Manim 脚本
2. ✅ 生成渲染脚本
3. ✅ 询问并执行渲染
4. ✅ 生成项目文档

## 🎨 配色方案

### 3Blue1Brown（默认）

```python
PRIMARY_COLOR = "#00FFFF"    # 青色
SECONDARY_COLOR = "#FF00FF"  # 洋红
ACCENT_COLOR = "#FFFF00"     # 黄色
BG_COLOR = "#171717"         # 深色背景
```

### Cyberpunk

```python
PRIMARY_COLOR = "#FF00FF"
SECONDARY_COLOR = "#00FFFF"
ACCENT_COLOR = "#FFFF00"
BG_COLOR = "#0A0E27"
```

### Nature

```python
PRIMARY_COLOR = "#7CFC00"
SECONDARY_COLOR = "#FF69B4"
ACCENT_COLOR = "#FFD700"
BG_COLOR = "#1B2631"
```

## 📦 场景模板库

### Intro Scene - 开场钩子

```python
from templates.intro_scene import IntroScene

class MyIntro(IntroScene):
    TOPIC = "Attention Mechanism"
    PRIMARY_COLOR = "#00FFFF"
```

**效果**: "But what is {topic}?" + 逐字显现 ✨

### Concept Scene - 核心讲解

```python
from templates.concept_scene import ConceptScene

class MyConcept(ConceptScene):
    CONCEPT_1 = "Query Vector"
    CONCEPT_2 = "Key Vector"
    CONCEPT_3 = "Value Vector"
```

### Conclusion Scene - 总结结尾

```python
from templates.conclusion_scene import ConclusionScene

class MyConclusion(ConclusionScene):
    TAKEAWAY_1 = "Simple and intuitive"
    TAKEAWAY_2 = "Mathematically precise"
    TAKEAWAY_3 = "Widely applicable"
```

## 🎬 完整案例

查看 [examples/attention_mechanism](./examples/attention_mechanism) 获取完整的注意力机制视频示例：

- ✅ 4 个完整场景
- ✅ 100 秒总时长
- ✅ 已验证渲染脚本
- ✅ 详细文档和注释

```bash
cd examples/attention_mechanism
./render_all.sh high
```

## 🔧 高级用法

### 自定义动画效果

```python
from manim import *

class CustomAnimation(Scene):
    def construct(self):
        # 出字效果 - 分阶段显示
        title_frame = Text("But what is")
        keyword = Text("Attention", color="#00FFFF")
        
        self.play(FadeIn(title_frame))
        self.play(Write(keyword))  # 逐字显现 ✨
        self.wait(1)
```

### 批量渲染优化

```bash
# 并行渲染多个场景
for scene in Intro Concept Conclusion; do
  manim -pqh script.py $scene &
done
wait
```

### 视频合成工作流

```bash
# 1. 合成配音
ffmpeg -i video.mp4 -i voiceover.mp3 \
  -c:v copy -c:a aac output.mp4

# 2. 添加背景音乐
ffmpeg -i video.mp4 -i music.mp3 \
  -filter_complex "[1:a]volume=0.1[a1];[0:a][a1]amix=inputs=2[a]" \
  -map 0:v -map "[a]" final.mp4
```

## 📊 性能对比

| 工具 | 迭代时间 | 精度 | 版本控制 | 协作 |
|------|---------|------|---------|------|
| **Manim** | ⚡ 2 分钟 | 🎯 数学精确 | ✅ Git | ✅ 代码审查 |
| After Effects | 🐌 20 分钟 | 👌 手动对齐 | ❌ 项目文件 | ⚠️ 文件传输 |
| PowerPoint | 🐌 30 分钟 | 😞 低精度 | ❌ 无 | ⚠️ 邮件 |

## 🎓 学习资源

- [Manim Community 官方文档](https://docs.manim.community/)
- [3Blue1Brown 频道](https://www.youtube.com/c/3blue1brown)
- [注意力机制示例](./examples/attention_mechanism)
- [完整技能文档](./SKILL.md)

## 🛠️ 故障排除

### 问题 1: `latex` 命令未找到

**解决**: 使用无 LaTeX 版本模板（已内置）

```python
# ❌ 需要 LaTeX
matrix = Matrix([[1, 2], [3, 4]])

# ✅ 无依赖实现
matrix = VGroup(
    Text("["), 
    VGroup(Text("1"), Text("2")).arrange(DOWN),
    Text("]")
).arrange(RIGHT)
```

### 问题 2: 渲染速度慢

**解决**: 使用低质量预览

```bash
# 快速预览（15秒渲染）
manim -pql script.py SceneName

# 最终渲染再用高质量
manim -pqh script.py SceneName
```

### 问题 3: 颜色显示不正确

**检查**: 确保配置了背景色

```python
config.background_color = "#171717"  # 必须设置
```

## 🤝 贡献

欢迎贡献！请查看 [CONTRIBUTING.md](./CONTRIBUTING.md)

**贡献方向**:
- 🎨 新的场景模板
- 🌈 新的配色方案
- 📚 使用案例和教程
- 🐛 Bug 修复和优化

## 📄 许可证

MIT License - 详见 [LICENSE](./LICENSE)

## 🙏 致谢

- [3Blue1Brown](https://www.3blue1brown.com/) - 灵感来源
- [Manim Community](https://www.manim.community/) - 核心引擎
- 所有贡献者和使用者

## 📬 联系方式

- GitHub Issues: [提交问题](https://github.com/AIPMAndy/andy-manim-video/issues)
- Email: andy@example.com
- Twitter: [@AIPMAndy](https://twitter.com/AIPMAndy)

---

**Made with ❤️ by Andy** | [GitHub](https://github.com/AIPMAndy) | [Website](https://andy.example.com)

⭐ 如果这个项目对你有帮助，请给一个 Star！

---

<!-- andy-author-card:start -->
## 作者 / About the author

**AI 酋长 Andy（Andy Liu，GitHub/X @AIPMAndy）**：前腾讯/百度 AI 产品专家，大模型独角兽前 VP，现专注 AI + 产品方法论创业。

微信 `AIPMAndy`（备注「andy-manim-video」） · [X @AIPMAndy](https://x.com/AIPMAndy) · [Telegram @AIPMAndy](https://t.me/AIPMAndy) · [个人官网 metaver.vip](https://metaver.vip/)

*AI Chief Andy (Andy Liu, @AIPMAndy on GitHub and X) is a former Tencent and Baidu AI product expert and former VP at an LLM unicorn, now a serial entrepreneur focused on AI and product methodology.*

### 作者的其他项目

- [AndySoul](https://github.com/AIPMAndy/AndySoul)：CLAUDE.md / AGENTS.md 规则模板，让 Claude Code、Codex、Cursor 少犯错
- [DNA Memory](https://github.com/AIPMAndy/dna-memory)：Claude Code、Codex 共用的本地 AI Agent 记忆 MCP
- [SafeSkill](https://github.com/AIPMAndy/safeskill)：装 AI Skill 之前，先扫危险命令、提示注入和密钥泄露
- [OpenClaw Skills 中文精选](https://github.com/AIPMAndy/awesome-openclaw-skills-CN)：OpenClaw Skills 分类整理，附国产模型接入指南
- [Grok Bot 中文攻略](https://aipmandy.github.io/grok-bot-handbook/)：AI Agent 中文教程

<!-- andy-author-card:end -->

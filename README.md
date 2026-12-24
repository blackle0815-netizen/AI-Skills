# AI-Skills

Personal AI skills and tools collection for agents.

## Skills Manager / 工具管家

专门负责所有 AI skill、开源工具、GitHub 资源的安装、维护、更新、分类与主动推荐。

- 主动扫描对话关键词，提前准备并分配适合的 skill/工具给其他 agent
- 维护本仓库与本地 `.grok/skills/` 清单
- 分类、更新、分析趋势

**创建方式**：在 Grok Bot 应用中 New → Create new agent，名称建议为「Skills Curator」或「工具管家」，描述与系统提示可直接使用本仓库与本地 skill 的内容。

## Saved Skills

| Skill | Purpose | Install / Link | Recommended Agents |
|-------|---------|----------------|--------------------|
| Deep Live Cam | Real-time single-image face swap / webcam deepfake | Fork: https://github.com/blackle0815-netizen/Deep-Live-Cam | Art / face / video agents |
| jcode | High-performance low-RAM Rust multi-agent coding harness | `curl -fsSL https://jcode.sh/install \| bash` | Coding / multi-agent |
| ui-ux-pro-max-skill | UI styles, palettes, fonts, UX guidelines database | `npm i -g ui-ux-pro-max-cli` then `uipro init` | Design / frontend |
| cinetic | Cinematic launch films & motion design from code (Remotion) | `npx skills add Leonxlnx/cinetic --skill cinetic-studio` | Video / motion |
| mattpocock/skills | Engineering skills (grill-me, tdd, code-review, etc.) | `npx skills add mattpocock/skills` | Engineering workflows |
| stringers | Indie mobile app stack: 300+ iOS UI styles, motions, paywalls, ASO, preflight, 520k-app intel | `npx skills add komako-workshop/stringers` | Mobile design / product |
| visualise | Inline interactive visuals (SVG diagrams, charts, explainers) in conversations | `npx skills add bentossell/visualise` or git clone | Visualization / explanation |
| skills-manager | Meta-skill for managing all the above | Local SKILL.md | Skills Curator bot |

All skills have local SKILL.md files in the Grok skills directory for automatic activation.

See individual skill folders under `skills/` for Chinese guides where available.

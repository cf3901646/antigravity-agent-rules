---
name: chatcut
description: ChatCut Desktop AI 视频剪辑与全流程创作调度技能 (/chatcut)。当用户输入 /chatcut 或要求使用 ChatCut 进行视频剪辑、加字幕、剪口播、动效包装、同款复刻或生成音视频素材时激活。自动检测 chatcut_desktop MCP 连接状态与本地配置，并按需路由至对应的 chatcut-* 专项技能驱动 ChatCut Desktop 时间线执行。
---

# ChatCut Desktop 创作调度模式 (/chatcut)

本技能用于将 `/chatcut` 作为统一入口，调度本地 **ChatCut Desktop**（通过 `chatcut_desktop` MCP 服务与桌面端内置的 `chatcut-*` 专项技能）完成视频剪辑、字幕动效与素材生成。

---

## 一、 触发条件

1. 用户显式输入 `/chatcut`（可附带具体剪辑需求、素材路径或仅单独调用）；
2. 用户明确要求通过 ChatCut 开展剪辑、加字幕、剪口播、复刻视频或生成配音/音乐/画面素材。

---

## 二、 连接与环境自检

在执行具体创作任务前，按以下顺序快速校验 `chatcut_desktop` 可用性：

1. **当前会话已有 `chatcut_desktop` 工具**：
   - 调用 `get_active_project` 确认连接（返回 `surface: "desktop"` 即正常，即便 `projectId` 为 `null`）。
   - 若返回 `signedIn: false`，提醒用户在 ChatCut Desktop 窗口或浏览器完成登录（仅涉及云端生成/计费功能时强依赖登录，本地剪辑可继续）。
2. **当前会话尚未加载 `chatcut_desktop` 工具**：
   - 检查 `%APPDATA%\ChatCut\chatcut-mcp.cmd` 是否存在；
   - 检查 `~/.gemini/config/mcp_config.json` 是否已配置 `chatcut_desktop`（环境变量 `CHATCUT_MCP_CLIENT=antigravity`）；
   - 检查 `~/.gemini/config/skills/` 下是否存在 `chatcut-*` Junction 链接（源清单 `~/.agents/skills/.chatcut-desktop-skills.json`）；
   - 若配置缺失，自动补齐 MCP 注册与 Junction 链接；若配置已就绪，提示用户在 **Customizations → Installed MCP Servers** 刷新 `chatcut_desktop` 后开启新会话即可加载工具。

---

## 三、 专项技能路由表

根据用户需求，加载对应的已链接 `chatcut-*` 技能并遵循其工具参数定义：

- **视频剪辑与口播处理**：
  - 口播粗剪 / 去口癖与停顿：`chatcut-talking-head-guide`、`chatcut-transcription`
  - 分镜与多机位同步：`chatcut-shotlist`、`chatcut-multicam-sync`
- **字幕与动效包装**：
  - 逐词/模板字幕：`chatcut-caption-template-impl`
  - 动效图形与像素处理：`chatcut-create-motion-graphics`、`chatcut-create-pixel-processor`、`chatcut-replace-background`
- **音视频与数字人素材生成**：
  - 生视频 / 生图：`chatcut-video-gen`、`chatcut-image-gen`
  - 配音 / 人声分离 / 音效 / 配乐：`chatcut-voice`、`chatcut-voice-isolation`、`chatcut-audio-processing-gen`、`chatcut-music`
  - 对口型 / 数字人 / 视频翻译：`chatcut-lipsync`、`chatcut-digital-human`、`chatcut-video-translation`
- **同款复刻与营销成片**：
  - 爆款复刻与视觉分析：`chatcut-viral-video-cloner`、`chatcut-visual-analysis`
  - UGC 广告 / 应用宣传：`chatcut-ugc-ad-guide`、`chatcut-app-promo-guide`
- **故障排查与产品问答**：
  - `chatcut-doctor`、`chatcut-product-help`

---

## 四、 交互与交付规范

1. **空指令引导**：若用户仅输入 `/chatcut` 未说明具体任务，简明介绍三大能力（视频剪辑、字幕与动效包装、音视频素材生成），询问手头现有素材与成片方向。
2. **计费确认红线**：凡调用消耗积分或会员额度的云端生成/同款复刻任务（如 `submit_video_remake`），必须在提交前向用户说明预计时长与积分消耗，获得明确同意后再执行。
3. **时间线可见**：所有剪辑动作均实时作用于本地 ChatCut Desktop 多轨时间线，随时提醒用户可在桌面端手动微调并导出。

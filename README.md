# 15 秒 AI 家庭反转短剧 Skill

[![《最后一块排骨》结尾动图](examples/last-rib/preview.gif)](examples/last-rib/last-rib-15s.mp4)

[播放完整 15 秒有声成片](examples/last-rib/last-rib-15s.mp4) · [剧本、参考图和提示词](examples/last-rib/script-and-prompt.md)

三个人、一张饭桌、一件日常小事。妈妈把最后一块排骨留给女婿，女儿却把用过的碗也推了过来。这个 Skill 把写剧本、复用角色和场景、生成对白、验片和加字幕串成一套流程。下一集可以沿用定妆和饭厅，换道具、对白和结尾。

## 安装

用 Git 把仓库放到 Codex 的 skills 目录。Windows 默认路径可用下面这条命令。

```powershell
git clone https://github.com/10291124jcjc-dotcom/guiji-family-twist-drama.git "$env:USERPROFILE/.codex/skills/guiji-family-twist-drama"
```

新开一个会话，输入下例。

> $guiji-family-twist-drama 沿用妈妈、女儿、女婿和饭厅，做一集《礼物盒》。女婿收到礼物，拆开才知道是什么活等着他。先给我 15 秒分镜和对白。

## 继续做下一集

1. [写剧本](references/episode-template.md)，安排预期、揭晓和最后的反应。
2. [复用或更换参考图](references/production.md)，用同一套演员和环境连接各个镜头。
3. [生成和加字幕](references/production.md)，按实际成片核对白、道具状态和结尾。
4. [换视频接口](references/video-api.md)，仓库带有 OpenRouter Seedance 2.5、MiniMax H3 和 Sand AI MAGI-2 的 API 配置。

本页的有声成片用 Renoise MAGI-2 一次生成，后期加了中文字幕并导出为 15 秒整。第三方 API 的配置和请求按官方文档与本地模拟验证。

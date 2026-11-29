# 视频 API 接入

《最后一块排骨》样片由 Renoise MCP 的 MAGI-2 生成。本页的三条 API 路线使用同一份 15 秒剧本和四张参考图，已核对服务商文档并通过本地请求及响应模拟，尚未提交付费生成。

| API 路线 | 模型 ID | 15 秒横屏参数 | 密钥变量 |
| --- | --- | --- | --- |
| OpenRouter | `bytedance/seedance-2.5` | `16:9`、`1080p`、有声 | `OPENROUTER_API_KEY` |
| MiniMax 直连 V2 | `MiniMax-H3` | `16:9`、`2K`、有声 | `MINIMAX_API_KEY` |
| Sand AI 直连 V2 | `magi-2` | `16:9`、`1080p`、有声 | `SAND_API_KEY` |

OpenRouter 的 Seedance 2.5 和 Sand AI 的 MAGI-2 支持最长 30 秒。MiniMax H3 支持 4–15 秒，分辨率可选 `480P`、`768P` 或 `2K`。三套配置均启用模型生成音频，实际人声、口型和时长以成片验收为准。 [OpenRouter 模型](https://openrouter.ai/bytedance/seedance-2.5) · [MiniMax 提交](https://platform.minimax.io/docs/api-reference/video-generation-v2-create) · [Sand AI MAGI-2](https://sand.ai/blog/magi-2)

Sand AI 直连需要已启用 MAGI-2 且有可用额度的组织密钥。用前在官方控制台核对访问权限与余额。 [Sand AI 快速开始](https://platform.sand.ai/docs/get-started/) · [Sand AI 定价和充值状态](https://platform.sand.ai/docs/model-pricing/)

## 准备剧本和参考图

1. 在仓库根目录运行命令。预览样片用 [原剧本提示词](../examples/last-rib/prompt.txt)。做下一集时复制它为 `episode.txt`，修改分秒、台词、动作和道具。
2. 样片可直接用下方 [饭厅](../assets/location/dining-room.png)、[妈妈](../assets/cast/mother.png)、[女儿](../assets/cast/daughter.png)、[女婿](../assets/cast/son-in-law.png) 的公开链接。如果服务商无法访问 GitHub Raw，换用服务商支持的托管地址。制作下一集时，可将自己的图放在 API 能读取的 HTTPS 地址上，签名链接有效期要覆盖任务。
3. 示例如下按饭厅、妈妈、女儿、女婿的顺序提交。脚本会把提示词里的 `{{DINING_ROOM}}`、`{{MOTHER}}`、`{{DAUGHTER}}`、`{{SON_IN_LAW}}` 转成带角色说明的图号。用纯文本写角色与图号也可以。

## 预览一次再提交

在 PowerShell 运行下方命令。`preview` 仅在本地渲染 JSON，会遮住图片链接的路径和签名。选任意一条路线。

```powershell
$assetBase = 'https://raw.githubusercontent.com/10291124jcjc-dotcom/guiji-family-twist-drama/main/assets'
$refs = @(
  '--image-url', "$assetBase/location/dining-room.png",
  '--image-url', "$assetBase/cast/mother.png",
  '--image-url', "$assetBase/cast/daughter.png",
  '--image-url', "$assetBase/cast/son-in-law.png"
)
$promptFile = 'examples/last-rib/prompt.txt'

python scripts/video_api.py --config references/openrouter-seedance.example.json preview `
  --model bytedance/seedance-2.5 --prompt-file $promptFile @refs `
  --duration 15 --ratio 16:9 --resolution 1080p

python scripts/video_api.py --config references/minimax-h3.example.json preview `
  --model MiniMax-H3 --prompt-file $promptFile @refs `
  --duration 15 --ratio 16:9 --resolution 2K

python scripts/video_api.py --config references/sand-magi2.example.json preview `
  --model magi-2 --prompt-file $promptFile @refs `
  --duration 15 --ratio 16:9 --resolution 1080p
```

要付费生成，在终端环境设置该路线的密钥变量和实际图片地址，核对本次费用后，把该条命令的 `preview` 改为 `run`，在末尾加 `--output episode.mp4`。脚本提交一次、打印任务 ID、轮询并下载 MP4。把密钥只放在终端环境中。

网络中断、下载失败或轮询超时后，用同一个配置和任务 ID 继续查，输出路径选还不存在的文件。

```powershell
python scripts/video_api.py --config references/openrouter-seedance.example.json resume `
  --task-id $taskId --output episode.mp4
```

`--timeout` 和 `--interval` 可写在子命令前，单位是秒。默认总时限 900 秒，每 10 秒查询一次。提交响应丢失时，先在服务商后台查有没有创建任务，再决定是否重跑。 [OpenRouter 下载](https://openrouter.ai/docs/guides/overview/multimodal/video-generation#downloading-the-video) · [MiniMax 查询](https://platform.minimax.io/docs/api-reference/video-generation-v2-query) · [Sand AI 查询](https://platform.sand.ai/docs/api-reference/#retrieve-a-generation)

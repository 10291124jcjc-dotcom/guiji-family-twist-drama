# 参考图、生成与验收

## 锁定三个人和一个场景

默认资产来自《最后一块排骨》。脸、妆发、服装、光线和道具在每个镜头之间要连得上。

| 用途 | 参考图 | 提示词里固定的内容 |
| --- | --- | --- |
| 饭厅 | [饭厅空景](../assets/location/dining-room.png) | 木餐桌、左侧窗、左后方门、吊灯和镜头轴线 |
| 妈妈 | [红黑套装](../assets/cast/mother.png) | 成熟面孔和身形、肩长卷发、红黑服装和奶油色鞋 |
| 女儿 | [暗酒红短裙](../assets/cast/daughter.png) | 低马尾、裙侧抽绳和深灰袜 |
| 女婿 | [灰色 T 恤](../assets/cast/son-in-law.png) | 短黑发、灰色上衣和深色长裤 |

剧本只改变饭桌上的事时，直接复用这四张图。需要换角色才用 ImageGen 重新出单人定妆，保留头到脚、脸和衣服清楚、站姿自然。环境图保持空场，让模型按剧本摆放人物和道具。整个系列可以换房间、服装和演员，单集以确认过的参考图为准。

## 走 Renoise MCP 的 MAGI-2

1. 在 Codex 连接 Renoise。尚未安装时，可在 Codex 里发下面这一句，再按连接页面登录。也可按供应商的命令行安装方式配置。[Renoise 官方安装文档](https://renoise.ai/docs/codex)
2. 查看账户和实时模型，读取 Renoise 的 `director` 和 `model-routing` 工作流。示例实跑模型是 `magi-2-cn`，用四张独立 `reference_image` 生成一条 15 秒、16:9、1080p 的视频，声音由模型随画面生成。
3. 上传本集参考图，将返回的 `@material:<id>` 分别写到提示词对应的角色和场景处。用 [排骨实测提示词](../examples/last-rib/prompt.txt) 的结构，写清机位方向、各段秒数、道具状态、普通话原句和说话人。字幕后期贴，生成时保持画面干净。
4. 按完整参数和全部参考图预估费用，向用户展示本次方案和估价，按 Renoise 要求获得本次扣费确认后提交。记下任务 ID，继续查询至完成，下载后核对。

```text
Install plugin from the repo https://github.com/renoise-ai/renoise-plugins-official
```

使用其他 API 时，按 [视频接口配置](video-api.md) 把同一组独立参考图和剧本提示词映射到对应服务。报价取决于接口、账户和规格。

## 成片验收和字幕

- 先看叙事。开头的道具完整露出，揭晓动作领先于反应，第一个承诺在结尾得到回应。排骨篇要能看到唯一那块排骨被夹起、在碗推过来时仍夹着、最后被放回原白盘。
- 再核声音。逐句听谁在说话，发声时间可以和分镜表有少量出入。字幕按实际音轨标时间。轻微环境音可以保留，重点是对白清楚、没有盖过结尾。
- 检查技术参数和最后关键帧。15 秒成片以实际音轨、画面和封装时长一起核验。若关键动作没做完，优先把问题定位到哪一段，再决定是否补生。再次提交有费用时按该接口的授权条件处理。
- 按 [实测 ASS](../examples/last-rib/subtitles.ass) 的样式换对白和时间，使用本机支持的中文字体。下面从仓库根目录执行，`raw.mp4` 是当前集下载的原始生成视频。片尾有可裁余量时用 `-t` 指定 15 秒；先确认最后一句和动作已经结束。使用 FFmpeg 和 libass。

```powershell
ffmpeg -i raw.mp4 -vf "setsar=1,ass=examples/last-rib/subtitles.ass" -af "atrim=end=15" -t 15 -c:v libx264 -pix_fmt yuv420p -c:a aac -movflags +faststart episode-15s.mp4
ffprobe -v error -show_entries stream=codec_name,width,height,duration:format=duration -of json episode-15s.mp4
```

排骨篇的示例字幕只适用于原生成片的对白时间。其他集将 ASS 文件里的台词和时间全部换成本集实际数据。

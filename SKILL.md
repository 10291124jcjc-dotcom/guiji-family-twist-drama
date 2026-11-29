---
name: guiji-family-twist-drama
description: 把一件家庭日常小事或用户提供的剧本做成 15 秒左右的真人风反转短剧。适用于复用已有演员和室内场景，换对白、道具和结尾做下一集，也支持先出剧本、参考图或生成提示词。
---

# 15 秒 AI 家庭反转短剧

把一个明确的预期和一个看得见的反转装进同一件小事。优先使用用户已确认的剧本和角色。用户只要策划、定妆或提示词时，做到指定阶段。

1. **写本集。** 用 [剧本模板](references/episode-template.md) 写清开场给什么预期、人物怎样接招、哪个动作使意思反过来、最后停在谁的反应上。每个镜头给出时段、说话人、逐字对白和道具状态。已有定稿时只调度镜头与表演。
2. **确定参考图。** 默认复用《最后一块排骨》的[妈妈](assets/cast/mother.png)、[女儿](assets/cast/daughter.png)、[女婿](assets/cast/son-in-law.png)和[饭厅空景](assets/location/dining-room.png)。换人、换装或换地点时用内置 ImageGen 补所需的独立图。视频提示词逐张绑定用途。最影响笑点的道具优先在文字里写清外形、数量和位置，难以保持时再补道具图。
3. **生成一条完整短片。** 默认做 15 秒、16:9，使用普通话对白。用 [Renoise MAGI-2 流程](references/production.md) 或用户选用的 [OpenRouter、MiniMax、MAGI-2 API](references/video-api.md)。以接口的实时能力核对能否一次生成、参考图数量、画幅、时长和声音。按所选服务要求确认费用后提交。
4. **验片、加字幕。** 对照 [制作与验收](references/production.md) 核对画幅、时间和音轨，以及谁说台词、道具状态、反转和结尾反应。字幕以成片实际发声为准。可以裁掉已经结束后的尾帧；有声对白和关键动作要保留完整。

[《最后一块排骨》实测](examples/last-rib/script-and-prompt.md)包含所用参考图、剧本、生成提示词和真实字幕时间戳。

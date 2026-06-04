---
name: volca-video
description: 火山方舟（Volcano Ark）AI视频生成技能，支持图生视频（I2V）。触发场景：AI视频生成、图生视频、将图片转为视频、AI视频创作。当用户提到"火山方舟视频"、"ark视频"、"seedance视频"、"图生视频"时使用此技能。
---

# volca-video - 火山方舟视频生成（图生视频）

## 核心信息

- **API端点**: `https://ark.cn-beijing.volces.com/api/v3/contents/generations/tasks`
- **模型**: `doubao-seedance-1-5-pro-251215`
- **认证**: `Authorization: Bearer $ARK_API_KEY`
- **API Key**: `bdf3347a-d068-456b-b4c3-cd8ec3ebdb3d`

## 视频生成流程

### Step 1: 创建视频任务

```bash
curl -X POST https://ark.cn-beijing.volces.com/api/v3/contents/generations/tasks \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $ARK_API_KEY" \
  -d '{
    "model": "doubao-seedance-1-5-pro-251215",
    "content": [
      {
        "type": "text",
        "text": "视频描述prompt --duration 5 --camerafixed false --watermark true"
      },
      {
        "type": "image_url",
        "image_url": {
          "url": "图片URL"
        }
      }
    ]
  }'
```

### Step 2: 轮询任务结果

```bash
curl -X GET https://ark.cn-beijing.volces.com/api/v3/contents/generations/tasks/{task_id} \
  -H "Authorization: Bearer $ARK_API_KEY"
```

**响应格式（成功）：**
```json
{
  "id": "cgt-xxx",
  "status": "succeeded",
  "content": { "video_url": "https://...mp4" },
  "resolution": "720p",
  "duration": 5,
  "framespersecond": 24
}
```

**注意：**
- 状态判断用 `== "succeeded"`（有d）
- 视频URL在 `content.video_url`（根字段content下，非数组）
- 轮询间隔建议3秒，超时设为120秒

## 参数说明
- `--duration 5`: 视频时长（秒），支持5/10秒
- `--camerafixed false`: 镜头运动，false=运镜，true=固定镜头
- `--watermark true`: 水印

## 输出路径
保存到：`D:\桌面\龙虾公主工作成果\视频剪辑\`

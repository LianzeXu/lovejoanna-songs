# LoveJoanna 曲谱库 🎀🎹

给 [LoveJoanna](https://github.com/LianzeXu) 儿童钢琴陪练 App 用的开放曲谱库。
App 启动时会从下面的地址在线加载曲谱，离线或加载失败时回退到 App 内置曲库。

**曲谱地址（raw）：**

```
https://raw.githubusercontent.com/LianzeXu/lovejoanna-songs/main/songs.json
```

## 文件格式

`songs.json` 是一个 JSON 对象：

```json
{
  "version": 1,
  "songs": [
    {
      "id": "twinkle",
      "title": "小星星",
      "subtitle": "莫扎特主题 · 入门",
      "difficulty": 1,
      "notes": [
        { "midi": 60, "beats": 1 },
        { "midi": 67, "beats": 2 }
      ]
    }
  ]
}
```

字段说明：

| 字段 | 含义 |
|---|---|
| `id` | 唯一英文标识，不要重复 |
| `title` | 曲名（显示给孩子） |
| `subtitle` | 副标题/来源说明 |
| `difficulty` | 难度 1~3（显示几颗星） |
| `notes` | 按演奏顺序排列的音 |
| `notes[].midi` | MIDI 音高编号，中央 C = 60，每半音 +1 |
| `notes[].beats` | 时值（拍），1 = 四分音符，2 = 二分，0.5 = 八分 |

常用音高对照：C4=60 D4=62 E4=64 F4=65 G4=67 A4=69 B4=71 C5=72。

## 怎么加一首新曲子

1. 编辑 `songs.json`，在 `songs` 数组里追加一个对象（照着上面的格式）。
2. 提交并推送到 `main` 分支。
3. App 里点曲库页右上角的刷新按钮 ⟳ 即可看到新曲子（raw 缓存可能有几分钟延迟）。

> 请只上传公版（public domain）旋律或你自己创作的曲子，避免版权纠纷。

## 许可

本库中的旋律均为公版儿歌/古典主题的简易单音改编，以 CC0 1.0 释放到公共领域，可自由使用。
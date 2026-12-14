# lovejoanna-songs

LoveJoanna 儿童钢琴陪练 App 的开放曲谱库。App 通过 raw URL 加载 `songs.json`（catalog v2，文件夹层级 + 双手原曲复音数据）。

## 曲库内容
- **车尔尼599**（Czerny Op.599）：100 首
- **车尔尼849**（Czerny Op.849）：28 首（No.28/29 待补）
- **布格缪勒**（Burgmüller Op.100）：21 首（No.20/22/24/25 待补）
- **儿歌**：5 首公版儿歌

每首原曲为双手复音 JSON（`events`：onset/duration/notes[midi,hand]），由公版 MusicXML / MIDI / ABC / chart 谱转换。

## 来源与许可（署名）
曲谱均为公版作品（Czerny 1791–1857，Burgmüller 1806–1874）。符号谱来源：

- **inq-OS/pianor**（MIT 仓库，逐曲 CC0-1.0）：车尔尼599 主体、布格缪勒 1–18 的 chart JSON。底本为 IMSLP #856415（CC0 Dorico 排版）经 OMR + 人工校对。
- **kimyir111/PPP**（逐曲声明 CC0 / public domain）：车尔尼599 部分、车尔尼849（Neru Hayashi 排版，via PDMX）、布格缪勒 19/21/23 的 MusicXML。
- **PDMX / Zenodo record 15571083**（数据集 CC-BY-4.0，逐曲 cc-zero）：车尔尼849 底本。署名：Neru Hayashi typeset, PDMX (https://zenodo.org/records/15571083), CC-BY-4.0。
- **Mutopia Project**（公版，底本 Collection Litolff）：布格缪勒参考来源。

转换工具与 App 代码见 LoveJoanna 工程。曲谱数据按上述许可自由再分发，保留本署名。

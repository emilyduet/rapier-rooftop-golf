# 屋頂迷你高爾夫｜手機打開就能玩的 3D 物理小遊戲

> Six-hole mini golf on Taiwanese apartment rooftops: potted plants, corrugated iron, a spinning vent, laundry lines, bouncy barrel lids and a water-tower slide. Pull back to aim, release to putt. Physics by Rapier, sound by Tone.js, rendering by three.js. Made by Claude Opus 5.6.

在台灣老公寓的屋頂打 6 洞迷你高爾夫：盆栽、鐵皮浪板、抽風機、曬衣場、水桶蓋、水塔溜滑梯。往後拉瞄準，放開打出去。

**直接玩（手機、電腦都可以，不用下載）：https://emilyduet.github.io/rapier-rooftop-golf/**

影片：https://youtu.be/JomCuQDWTlk

![水塔溜滑梯](media/slide.jpg)

## 怎麼玩

1. 手指（或滑鼠）往後拉，瞄準方向；拉越長，力道越大，放開就打出去。
2. 先想路線：有轉角就先打到轉角，不要直直瞄洞口。
3. 掉下屋頂加一桿，回到原來的位置；每洞最多 8 桿。

| 曬衣場 | 手機直式 |
|---|---|
| ![曬衣場](media/laundry.jpg) | ![手機直式](media/phone.jpg) |

## 我們的實測

- Claude Opus 5.6 做這一款花了 41 分 57 秒，輸出 176,286 個 token，遊戲程式 502 行。
- 手機尺寸：六洞 13 桿（標準 16 桿），三洞一桿進，每秒 60 格，0 個錯誤。
- 電腦尺寸：六洞 17 桿，每秒 60 格，0 個錯誤。
- 照路線打第一桿、手會抖，每洞 300 次，一桿進洞的機率：盆栽 70%、鐵皮浪板 71%、抽風機 32%、曬衣場 17%、水桶蓋 60%、水塔 33%。
- 每一桿都直直瞄洞口：前五洞就打了 25 桿。示範的打法是先試打再挑出來的，球路都是 Rapier 真的算的。
- 用電腦模擬的手機觸控（390x844）和滑鼠（1280x720）玩過，沒有在每一種實體手機上測過，有問題歡迎開 issue。

## 踩到的坑

- **鐵皮浪板過不去**：浪紋太深球會卡住。物理用的浪紋改淺到 0.0025，看得到的留 0.013。
- **水塔像水泥**：不鏽鋼要好看靠反射，重畫一張環境圖就好了。
- **一直掉下去打不完**：亂打測試發現 8 桿上限不會生效，補好了。

## 自己改

1. 按右上角 Code → Download ZIP，解壓縮。
2. 在資料夾裡開一個本機網站（直接點兩下 index.html 不行，瀏覽器會擋）：有 Python 就執行 `python -m http.server 8000`，再打開 http://localhost:8000 。
3. 把 `prompt.txt` 和 `KIT.md` 貼給 Claude Code，說你想改什麼。

網址加 `?demo=1` 會自動玩，加 `?perf=1` 會顯示 fps 和物理花的時間。

## 裡面有什麼

- `index.html`：整個遊戲
- `vendor/kit.js`：我們寫的小工具，把畫面、物理、聲音接起來（用法看 `KIT.md`）
- `prompt.txt`：給 Claude 的題目原文
- `design-notes.md`：Claude 做完自己寫的筆記
- `vendor/rapier`、`vendor/tone`、`vendor/three`：原專案的檔案和授權

## 授權

我們寫的部分採 [CC BY-NC 4.0](LICENSE)：歡迎玩、改、分享，請標示 EmilyDuet 並附上這個專案的連結，不可以商業使用。

[Rapier](https://github.com/dimforge/rapier.js)（Apache-2.0）、[Tone.js](https://github.com/Tonejs/Tone.js)（MIT）、[three.js](https://github.com/mrdoob/three.js)（MIT）照原專案的授權。這是個人研究作品，跟這三個專案沒有合作關係。

製作：[EmilyDuet](https://www.youtube.com/channel/UC3T-DiCgDp4_JdcTGE6ZIFQ)

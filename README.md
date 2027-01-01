# 2027 REALTIME YEAR PROGRESS (2027年 リアルタイム終了率・残り秒数速報)

2027年が何パーセント終了したか（小数第8位・60fps補間）および残り秒数をリアルタイム表示する静的Webサイトです。ビルド不要でそのまま GitHub Pages に公開できます。

## 主な機能
- **リアルタイム計測 (60fps)**: 年間終了率（小数第8位）、残り秒数、残り日・時・分・秒、次の1%到達カウントダウン、今日・今月の終了率
- **Shorts / Reels / ストーリーズ録画モード**:
  - `録画クリーン表示`（ショートカット `C` / 解除 `Esc`）でUIを全消去
  - `9:16`（縦型動画）・`1:1`（フィード）・`Web標準` のアスペクト比切替
  - `5秒REC演出` / `15秒REC`（3秒カウントダウン後に自動でUI非表示＋0%→現在値スイープ演出）
- **SNS拡散導線**:
  - クリック時点の正確な経過率・残り秒数を動的挿入する X (Twitter) ポスト共有（`github.io` 公開時は自動でサイトURLを付与）
  - ブラウザ内 Canvas による高解像度スナップショット PNG 生成（`1200x630` 横長 / `1080x1920` 縦型）
- **マイ目標カウントダウン連動**: `localStorage` 保存による個人目標の同時進捗トラッキング

## GitHub Pages 公開手順（コマンド一発）

```bash
git init
git add .
git commit -m "Initial deploy: 2027 realtime year progress"
gh repo create year-progress-2027 --public --source=. --remote=origin --push
gh api repos/:owner/year-progress-2027/pages -X POST -F build_type=legacy -F "source[branch]=main" -F "source[path]=/"
```

※ OGP画像（`ogp.png`）をXカードで絶対URL認識させたい場合は、`index.html` 11行目の `content="ogp.png"` を `https://<あなたのGitHubユーザー名>.github.io/year-progress-2027/ogp.png` に書き換えてください。

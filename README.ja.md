<div align="center">

[English](README.md) · [한국어](README.ko.md) · **日本語** · [中文](README.zh.md)

<img src="https://capsule-render.vercel.app/api?type=rect&height=150&color=0:000000,50:0d0221,100:000000&text=NEWJEANS&fontSize=54&fontColor=00F5D4&desc=%E3%83%95%E3%82%A1%E3%83%B3%E3%82%A2%E3%83%BC%E3%82%AB%E3%82%A4%E3%83%96%20%C2%B7%20%E9%9D%9E%E5%85%AC%E5%BC%8F%E3%83%95%E3%82%A1%E3%83%B3%E3%83%9A%E3%83%BC%E3%82%B8&descAlignY=73&descSize=15&stroke=9B5DE5&strokeWidth=1" alt="NEWJEANS" width="100%" />

# 🐰 NewJeans — Fan Archive

**NewJeans の瞬間を集めた非公式ファンアーカイブ。ギャラリー・ミュージックビデオ・アルバム・ステージ・ゲストブックを1ページに。**

<a href="https://bigad2007.github.io/New-Jeans/"><img src="https://img.shields.io/badge/%E7%AB%8B%E5%8D%B3%E8%A6%8B%E3%82%8B-00F5D4?style=for-the-badge&logo=googlechrome&logoColor=000000" alt="Live site" /></a>
<img src="https://img.shields.io/badge/HTML-9B5DE5?style=for-the-badge&logo=html5&logoColor=000000" alt="HTML" />
<img src="https://img.shields.io/badge/JavaScript-00F5D4?style=for-the-badge&logo=javascript&logoColor=000000" alt="JavaScript" />
<img src="https://img.shields.io/badge/%E9%9D%9E%E5%96%B6%E5%88%A9%E3%83%95%E3%82%A1%E3%83%B3%E3%83%97%E3%83%AD%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88-9B5DE5?style=for-the-badge&labelColor=000000" alt="Fan project" />

</div>

---

## ⚠️ 重要なお知らせ

> このプロジェクトは**純粋なファン心で作られた非営利のファンアーカイブ**です。
>
> - 商用利用・再配布・無断転用を**固く禁じます**。
> - このサイトは **ADOR · HYBE および関連する権利者とは一切関係ありません。**
> - すべての音楽・画像・映像の著作権は **ADOR · HYBE · NewJeans** および各権利者にあります。
> - Fork や参照をする場合は、必ず**同じファン目的**でのみ使ってください。

---

## ✨ ページ構成

| セクション | 内容 |
|---|---|
| 🎬 ヒーロー | タイポグラフィ中心のオープニング＋マーキー帯 |
| 📸 ギャラリー | メンバー写真のグリッド |
| 🎥 ミュージックビデオ | YouTube サムネイルカード → クリックで**モーダル再生** |
| 👤 メンバー | 5人のプロフィールカード |
| 💿 アルバム | ディスコグラフィー |
| 🕰️ タイムライン | デビューから現在まで |
| 🎤 ステージ | 出演した公演の記録 |
| 🎵 プレイヤー | 下部のミニプレイヤー（曲一覧・再生・シーク） |
| 💌 ゲストブック | 匿名メッセージ、1時間クールダウン |

---

## 🧠 仕組み

静的なページ1枚です。サーバーもログインもなく、すべての操作はブラウザ内で完結します。

```mermaid
flowchart TD
    A["index.html 読み込み"] --> B["スクロールリビール<br/>IntersectionObserver"]
    A --> C["MV カード<br/>YouTube サムネイル"]
    A --> D["ミニプレイヤー初期化"]
    A --> E["ゲストブック描画"]

    C -->|"カードクリック"| C1["モーダルを開く<br/>iframe に embed URL を注入"]
    C1 -->|"背景クリック / 閉じる"| C2["iframe の src を空に<br/>モーダルを閉じる"]

    D --> D1["再生ボタン"]
    D1 -->|"再生"| D2["1秒タイマーで進行<br/>曲が終われば次の曲へ"]
    D1 -->|"一時停止"| D3["タイマー停止"]
    D --> D4["30秒ごとに曲を自動切替<br/>（再生中でないとき）"]
    D --> D5["進行バーをクリック → 位置移動"]

    E --> E1["localStorage から一覧を読む"]
    E1 --> E2{"1時間クールダウン中?"}
    E2 -->|"はい"| E3["残り時間を表示・入力ロック"]
    E2 -->|"いいえ"| E4["メッセージ作成 → 保存<br/>クールダウン開始・一覧更新"]
```

### 実装のディテール

1. **スクロールリビール** — `IntersectionObserver` が画面に入った要素にだけ `visible` クラスを付けます。スクロール位置を毎回計算しないので滑らかです。
2. **映像モーダル** — カードは YouTube ID だけを持ち、クリックした瞬間に `iframe` を作ります。閉じるときに `src` を空にして再生を確実に切ります。
3. **プレイヤー** — 実際の音声ファイルではなく**曲名と長さのデータ**で動くシミュレーションプレイヤーです。1秒ごとに再生位置を進め、進行バーを押すとその位置へ移動します。
4. **ゲストブック** — `localStorage` に匿名メッセージを保存します。同じブラウザでしか見えず、連投を防ぐため**1時間のクールダウン**を置いています。残り時間は1秒ごとに更新されます。
5. **ページ内に言語切替はありません** — 画面の文言は韓国語中心で、ラテン文字のラベル（例: `Members`）を装飾として併用しています。

---

## 🗂️ 構成

```text
New-Jeans/
├── index.html   # マークアップ・スタイル・インタラクション全体（単一ファイル）
└── README.md
```

---

## 🚀 実行

```bash
git clone https://github.com/bigad2007/New-Jeans.git
cd New-Jeans
python3 -m http.server 8000
# http://localhost:8000
```

- インストールもビルドもありません。
- 公開済みページ: <https://bigad2007.github.io/New-Jeans/>
- ゲストブックは `localStorage` を使うため**ブラウザごと**に保存されます。他の人の書き込みは見えません。

---

## ⚠️ 注意点

- ギャラリー画像は報道機関・コミュニティなど**外部 URL を参照**しています。元が消えると画像が崩れます。
- YouTube 動画は各動画の公開状態によって再生できないことがあります。
- サーバーがないため、ゲストブックは**端末の中だけ**に残ります。ブラウザのデータを消すと一緒に消えます。
- このサイトは公式ページではありません。お知らせやスケジュールは公式チャンネルで確認してください。

---

<div align="center">

### 🔗 作った人

<a href="https://www.youtube.com/@Bigad2007"><img src="https://img.shields.io/badge/YouTube-FF0033?style=for-the-badge&logo=youtube&logoColor=FFFFFF" alt="YouTube" /></a>
<a href="https://discord.gg/bE5fAxyNWj"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=FFFFFF" alt="Discord" /></a>

<sub>© 2026 <b>Bigad</b> · 非営利ファンプロジェクト</sub>

</div>

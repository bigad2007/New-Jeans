<div align="center">

[English](README.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · **中文**

<img src="https://capsule-render.vercel.app/api?type=rect&height=150&color=0:000000,50:0d0221,100:000000&text=NEWJEANS&fontSize=54&fontColor=00F5D4&desc=%E7%B2%89%E4%B8%9D%E6%A1%A3%E6%A1%88%20%C2%B7%20%E9%9D%9E%E5%AE%98%E6%96%B9%E7%B2%89%E4%B8%9D%E9%A1%B5&descAlignY=73&descSize=15&stroke=9B5DE5&strokeWidth=1" alt="NEWJEANS" width="100%" />

# 🐰 NewJeans — Fan Archive

**收集 NewJeans 各种时刻的非官方粉丝档案：图集、MV、专辑、舞台和留言板都在一页里。**

<a href="https://bigad2007.github.io/New-Jeans/"><img src="https://img.shields.io/badge/%E7%AB%8B%E5%8D%B3%E6%9F%A5%E7%9C%8B-00F5D4?style=for-the-badge&logo=googlechrome&logoColor=000000" alt="Live site" /></a>
<img src="https://img.shields.io/badge/HTML-9B5DE5?style=for-the-badge&logo=html5&logoColor=000000" alt="HTML" />
<img src="https://img.shields.io/badge/JavaScript-00F5D4?style=for-the-badge&logo=javascript&logoColor=000000" alt="JavaScript" />
<img src="https://img.shields.io/badge/%E9%9D%9E%E7%9B%88%E5%88%A9%E7%B2%89%E4%B8%9D%E9%A1%B9%E7%9B%AE-9B5DE5?style=for-the-badge&labelColor=000000" alt="Fan project" />

</div>

---

## ⚠️ 重要声明

> 本项目是**纯粹出于喜爱制作的非营利粉丝档案**。
>
> - **严禁**商用、再分发和未授权挪用。
> - 本网站与 **ADOR · HYBE 及相关权利方没有任何关系**。
> - 所有音乐、图片、视频的著作权归 **ADOR · HYBE · NewJeans** 及各权利方所有。
> - 如需 Fork 或参考，请务必只用于**同样的粉丝目的**。

---

## ✨ 页面构成

| 版块 | 内容 |
|---|---|
| 🎬 首屏 | 以排版为主的开幕，加一条 marquee 滚动带 |
| 📸 图集 | 成员照片网格 |
| 🎥 MV | YouTube 缩略图卡片 → 点击**在弹窗里播放** |
| 👤 成员 | 五位成员的个人卡片 |
| 💿 专辑 | 作品目录 |
| 🕰️ 时间线 | 从出道到现在 |
| 🎤 舞台 | 演出记录 |
| 🎵 播放器 | 底部迷你播放器（曲目 · 播放 · 拖动） |
| 💌 留言板 | 匿名留言，1 小时冷却 |

---

## 🧠 工作原理

一张静态页面。没有服务器，也没有登录，所有交互都在浏览器里完成。

```mermaid
flowchart TD
    A["加载 index.html"] --> B["滚动显现<br/>IntersectionObserver"]
    A --> C["MV 卡片<br/>YouTube 缩略图"]
    A --> D["初始化迷你播放器"]
    A --> E["渲染留言板"]

    C -->|"点击卡片"| C1["打开弹窗<br/>把 embed URL 注入 iframe"]
    C1 -->|"点背景 / 关闭"| C2["清空 iframe 的 src<br/>关闭弹窗"]

    D --> D1["播放按钮"]
    D1 -->|"播放"| D2["每秒推进进度<br/>一曲结束自动下一首"]
    D1 -->|"暂停"| D3["停止计时"]
    D --> D4["每 30 秒自动切歌<br/>（未播放时）"]
    D --> D5["点进度条 → 跳到该位置"]

    E --> E1["从 localStorage 读取列表"]
    E1 --> E2{"处于 1 小时冷却中?"}
    E2 -->|"是"| E3["显示剩余时间 · 锁定输入"]
    E2 -->|"否"| E4["填写留言 → 保存<br/>开始冷却 · 刷新列表"]
```

### 实现细节

1. **滚动显现** — `IntersectionObserver` 只给进入视口的元素加 `visible` 类，不用每次计算滚动位置，所以很顺滑。
2. **视频弹窗** — 每张卡片只存 YouTube ID，点击的那一刻才创建 `iframe`。关闭时清空 `src`，确保播放真的断掉。
3. **播放器** — 不用真实音频文件，而是靠**曲名和时长数据**运行的模拟播放器。每秒推进位置，点进度条就跳过去。
4. **留言板** — 匿名留言存在 `localStorage` 里，只有同一个浏览器能看到；为防刷屏设了**1 小时冷却**，剩余时间每秒刷新。
5. **页面内没有语言切换** — 屏幕文案以韩语为主，拉丁字母标签（例如 `Members`）作为装饰一起使用。

---

## 🗂️ 目录结构

```text
New-Jeans/
├── index.html   # 结构 · 样式 · 全部交互（单文件）
└── README.md
```

---

## 🚀 运行

```bash
git clone https://github.com/bigad2007/New-Jeans.git
cd New-Jeans
python3 -m http.server 8000
# http://localhost:8000
```

- 不用安装，也不用构建。
- 已部署的页面：<https://bigad2007.github.io/New-Jeans/>
- 留言板用 `localStorage`，所以是**每个浏览器各存一份**，看不到别人的留言。

---

## ⚠️ 注意事项

- 图集图片**引用外部 URL**（媒体和社区等），原图下架就会裂图。
- YouTube 视频能否播放取决于各视频的公开状态。
- 没有服务器，留言只**留在你的设备上**。清除浏览器数据就会一起消失。
- 本网站不是官方页面，公告和日程请以官方渠道为准。

---

<div align="center">

### 🔗 制作者

<a href="https://www.youtube.com/@Bigad2007"><img src="https://img.shields.io/badge/YouTube-FF0033?style=for-the-badge&logo=youtube&logoColor=FFFFFF" alt="YouTube" /></a>
<a href="https://discord.gg/bE5fAxyNWj"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=FFFFFF" alt="Discord" /></a>

<sub>© 2026 <b>Bigad</b> · 非营利粉丝项目</sub>

</div>

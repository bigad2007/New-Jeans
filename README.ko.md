<div align="center">

[English](README.md) · **한국어** · [日本語](README.ja.md) · [中文](README.zh.md)

<img src="https://capsule-render.vercel.app/api?type=rect&height=150&color=0:000000,50:0d0221,100:000000&text=NEWJEANS&fontSize=54&fontColor=00F5D4&desc=Fan%20Archive%20%C2%B7%20%EB%B9%84%EA%B3%B5%EC%8B%9D%20%ED%8C%AC%20%ED%8E%98%EC%9D%B4%EC%A7%80&descAlignY=73&descSize=15&stroke=9B5DE5&strokeWidth=1" alt="NEWJEANS" width="100%" />

# 🐰 NewJeans — Fan Archive

**뉴진스의 순간들을 모아둔 비공식 팬 아카이브. 한 페이지에서 갤러리·뮤직비디오·음반·무대·방명록을.**

<a href="https://bigad2007.github.io/New-Jeans/"><img src="https://img.shields.io/badge/바로_보기-00F5D4?style=for-the-badge&logo=googlechrome&logoColor=000000" alt="Live site" /></a>
<img src="https://img.shields.io/badge/HTML-9B5DE5?style=for-the-badge&logo=html5&logoColor=000000" alt="HTML" />
<img src="https://img.shields.io/badge/JavaScript-00F5D4?style=for-the-badge&logo=javascript&logoColor=000000" alt="JavaScript" />
<img src="https://img.shields.io/badge/비영리_팬_프로젝트-9B5DE5?style=for-the-badge&labelColor=000000" alt="Fan project" />

</div>

---

## ⚠️ 중요 고지

> 이 프로젝트는 **순수한 팬심으로 제작된 비영리 팬 아카이브**입니다.
>
> - 상업적 이용, 재배포, 무단 도용을 **엄격히 금지**합니다.
> - 이 사이트는 **ADOR · HYBE 및 관련 권리자와 일체 관련이 없습니다.**
> - 모든 음악, 이미지, 영상의 저작권은 **ADOR · HYBE · 뉴진스** 및 각 권리자에게 있습니다.
> - Fork하거나 참고할 경우, 반드시 **동일한 팬 목적**으로만 사용해 주세요.

---

## ✨ 페이지 구성

| 섹션 | 내용 |
|---|---|
| 🎬 히어로 | 타이포그래피 중심의 오프닝 + marquee 띠 |
| 📸 갤러리 | 멤버 사진 그리드 |
| 🎥 뮤직비디오 | YouTube 썸네일 카드 → 클릭 시 **모달에서 재생** |
| 👤 멤버 | 다섯 명의 프로필 카드 |
| 💿 음반 | 디스코그래피 |
| 🕰️ 타임라인 | 설립부터 지금까지 |
| 🎤 무대 | 함께한 공연 기록 |
| 🎵 플레이어 | 하단 미니 플레이어 (곡 목록·재생·탐색) |
| 💌 방명록 | 익명 메시지, 1시간 쿨다운 |

---

## 🧠 작동 원리

정적 페이지 하나입니다. 서버도 로그인도 없고, 모든 상호작용은 브라우저 안에서 끝납니다.

```mermaid
flowchart TD
    A["index.html 로드"] --> B["스크롤 리빌<br/>IntersectionObserver"]
    A --> C["뮤직비디오 카드<br/>YouTube 썸네일"]
    A --> D["미니 플레이어 초기화"]
    A --> E["방명록 렌더"]

    C -->|"카드 클릭"| C1["모달 열기<br/>iframe 에 embed URL 주입"]
    C1 -->|"배경 클릭 / 닫기"| C2["iframe src 비우기<br/>모달 닫기"]

    D --> D1["재생 버튼"]
    D1 -->|"재생"| D2["1초 타이머로 진행<br/>곡 끝나면 다음 곡"]
    D1 -->|"일시정지"| D3["타이머 정지"]
    D --> D4["30초마다 곡 자동 전환<br/>(재생 중이 아닐 때)"]
    D --> D5["진행 바 클릭 → 위치 이동"]

    E --> E1["localStorage 에서 목록 읽기"]
    E1 --> E2{"1시간 쿨다운 중?"}
    E2 -->|"예"| E3["남은 시간 표시 · 입력 잠금"]
    E2 -->|"아니오"| E4["메시지 작성 → 저장<br/>쿨다운 시작 · 목록 갱신"]
```

### 구현 디테일

1. **스크롤 리빌** — `IntersectionObserver`가 화면에 들어온 요소에만 `visible` 클래스를 붙입니다. 스크롤 위치를 매번 계산하지 않아 부드럽습니다.
2. **영상 모달** — 카드마다 YouTube ID만 들고 있다가, 클릭한 순간에만 `iframe`을 만듭니다. 닫을 때 `src`를 비워 재생을 확실히 끊습니다.
3. **플레이어** — 실제 오디오 파일 대신 **곡명과 길이 데이터**로 동작하는 시뮬레이션 플레이어입니다. 1초마다 재생 위치를 올리고, 진행 바를 누르면 그 위치로 이동합니다.
4. **방명록** — `localStorage`에 익명 메시지를 저장합니다. 같은 브라우저에서만 보이고, 도배를 막기 위해 **1시간 쿨다운**을 둡니다. 남은 시간은 1초마다 갱신됩니다.
5. **다국어 텍스트 없음** — 화면 문구는 한국어 중심이고, 라틴 문자 라벨(예: `Members`)을 장식 요소로 함께 씁니다.

---

## 🗂️ 구조

```text
New-Jeans/
├── index.html   # 마크업 · 스타일 · 인터랙션 전체 (단일 파일)
└── README.md
```

---

## 🚀 실행

```bash
git clone https://github.com/bigad2007/New-Jeans.git
cd New-Jeans
python3 -m http.server 8000
# http://localhost:8000
```

- 설치도 빌드도 없습니다.
- 이미 배포된 페이지: <https://bigad2007.github.io/New-Jeans/>
- 방명록은 `localStorage`를 쓰므로 **브라우저마다 따로** 저장됩니다. 다른 사람의 글은 보이지 않습니다.

---

## ⚠️ 알아둘 점

- 갤러리 이미지는 언론사·커뮤니티 등 **외부 URL을 참조**합니다. 원본이 내려가면 이미지가 깨질 수 있습니다.
- YouTube 영상은 각 영상의 공개 상태에 따라 재생되지 않을 수 있습니다.
- 방명록은 서버가 없어 **기기 안에만** 남습니다. 브라우저 데이터를 지우면 함께 사라집니다.
- 이 사이트는 공식 페이지가 아닙니다. 공지·일정은 공식 채널을 확인하세요.

---

<div align="center">

### 🔗 만든 사람

<a href="https://www.youtube.com/@Bigad2007"><img src="https://img.shields.io/badge/YouTube-FF0033?style=for-the-badge&logo=youtube&logoColor=FFFFFF" alt="YouTube" /></a>
<a href="https://discord.gg/bE5fAxyNWj"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=FFFFFF" alt="Discord" /></a>

<sub>© 2026 <b>Bigad</b> (비가드) · 비영리 팬 프로젝트</sub>

</div>

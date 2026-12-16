# 대한예수교장로회 세계참빛교회 홈페이지

서울 광진구 용마산로 174 SK아파트상가 2층 201호에 있는 세계 참빛 교회의 공식 홈페이지입니다.
GitHub Pages로 공개됩니다: <https://worldchambit.github.io/>

- 저장소: `worldchambit/worldchambit.github.io` (단체 계정 WorldChambit)
- 주소: <https://worldchambit.github.io/>

## 구성

| 파일 | 설명 |
| --- | --- |
| `index.html` | 홈페이지 전체 (한 장으로 된 페이지). 금주의 설교·주보, 교회 소식, 기도제목, 주간 교회 활동, 예배 안내, 오시는 길 |
| `logo-header.png` | 상단 로고 (파비콘으로도 사용) |
| `hero-church.jpg` | 메인 배너 배경 사진 |
| `robots.txt`, `sitemap.xml` | 검색엔진 수집용 |
| `.nojekyll` | GitHub Pages에서 Jekyll 처리를 건너뛰게 하는 파일 |

## 주간 활동 올리기

`index.html` 안의 `const INITIAL_POSTS = [ ... ]` 목록 맨 앞에 글을 하나 추가하면
홈 화면 '주간 교회 활동'과 활동 페이지에 최신 글이 먼저 나옵니다.
지금은 목록이 비어 있어 두 곳 모두 "등록된 주간 교회 활동이 아직 없습니다" 안내가 표시됩니다.

```js
{
  id: "p1",
  category: "예배·모임",              // 예배·모임 / 봉사·나눔 / 다음세대
  date: "2026.12.20",
  title: "글 제목",
  excerpt: "목록에 보이는 한 줄 요약",
  body: "본문. 줄바꿈은 그대로 보입니다.",
  gradient: "linear-gradient(135deg, #253447 0%, #4b617d 100%)"
}
```

금주의 설교는 `SERMONS`, 주보는 `BULLETINS`, 교회 소식은 `BOARDS.news` 목록을 고치면 됩니다.
사진을 넣고 싶으면 저장소에 이미지를 올리고 `activity-thumb` 대신 `<img>`를 쓰도록 바꾸면 됩니다.

## 오시는 길

지도는 OpenStreetMap 무료 임베드를 쓰고 있고(키 필요 없음), 카카오맵·네이버지도·구글지도 버튼이 함께 있습니다.
좌표는 `37.568866, 127.086495` (용마산로 174, 우 04938)입니다.

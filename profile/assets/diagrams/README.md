# 다이어그램 원본

README에 넣는 그림은 `.svg`이고, 수정할 때는 같은 이름의 `.html`(원본)을 고칩니다. SVG를 직접 고치지 않습니다.

| 원본 | 그림 | 사용 위치 |
|---|---|---|
| `diagnosis-flow.html` | 입력부터 진단 기준 도출, AI 점검, 근거 검증, 리포트, 재진단까지의 흐름 | [README](../../README.md#how-it-works) |
| `system-overview.html` | 웹·GitHub·CI·터미널에서 TAKI Frontend, Server, Engine으로 이어지는 구성 | [README](../../README.md#repositories) |

## 디자인 기준

TAKI Engine·Server·Frontend 저장소의 다이어그램과 같은 기준을 따릅니다.

- 라이트 모드는 남색 `#182454`와 청록색 `#0f766e`, 다크 모드는 `#f1f5f9`와 `#2dd4bf`를 씁니다. 강조색은 그림마다 한두 곳에만 씁니다.
- 라이트 색은 SVG 요소의 속성으로, 다크 색은 `@media (prefers-color-scheme: dark)` 규칙으로 넣어 SVG 하나가 색 모드에 맞춰 바뀝니다.
- 글꼴은 시스템 글꼴입니다. GitHub는 SVG를 `<img>`로 보여 줄 때 웹 글꼴을 불러오지 않습니다.
- 너비는 800px입니다.

## SVG 다시 만들기

[diagram-design](https://github.com/cathrynlavery/diagram-design) 스킬의 스크립트를 씁니다.

```bash
SKILL=<diagram-design 설치 경로>/skills/diagram-design
python3 "$SKILL/scripts/self_check.py" --offline profile/assets/diagrams/<이름>.html
python3 "$SKILL/scripts/verify_geometry.py" profile/assets/diagrams/<이름>.html
python3 "$SKILL/scripts/export_svg.py" profile/assets/diagrams/<이름>.html profile/assets/diagrams/<이름>.svg --system-fonts
```

내보낸 SVG를 브라우저에서 라이트·다크 모드로 열어 글자 잘림과 연결선을 확인합니다.

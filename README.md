# pet

PyQt6로 만든 macOS 데스크톱 펫. `pet.py` 한 파일이 전부입니다.

투명하고 테두리 없는 창에 도트 캐릭터가 떠 있고, 커서를 따라오거나 화면을 돌아다닙니다. 우클릭 메뉴와 단축키로 크기·동작을 바꿀 수 있습니다.

## 기능

- 투명 · 테두리 없음 · 항상 위 창
- 도트가 흐려지지 않도록 정수 배율로만 확대 (안티앨리어싱 끄기)
- 커서 따라오기 (`F`), 드래그로 위치 이동, 화면 가장자리에서 미끄러지듯 움직임
- 우클릭 메뉴: 따라오기, 크게/작게/기본 크기, 메모, 집중 25분, 화면 캡처, 클립보드 기록 보기·정리, 열기, 닫기
- 마지막 위치와 크기를 `state.json`에 저장

## 실행

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install PyQt6
python3 pet.py sprite.png
```

이미지 없이 실행하면 투명 창만 뜹니다. 스프라이트는 `sprite.png`, `robot.png`, `grid.png` 중 원하는 파일을 넘기면 됩니다.

종료는 `Q` 또는 `stop.command` (`pkill -f pet.py`).

## 단축키

| 키 | 동작 |
| --- | --- |
| `F` | 따라오기 켜기/끄기 |
| `+` / `-` / `0` | 크게 / 작게 / 기본 크기 |
| `Q` | 닫기 |

## 파일

```
pet/
├── pet.py          # 앱 전체 (PyQt6)
├── sprite.png      # 기본 스프라이트
├── robot.png       # 로봇 스프라이트
├── grid.png        # 격자 이미지
└── stop.command    # 실행 중인 펫 종료
```

> 상세 규칙은 [AGENTS.md](AGENTS.md)를 참고하세요.

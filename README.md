# 스킬 처방전 (Skill Rx)

내 PC와 하는 일에 맞는 AI 에이전트 스킬을 골라 하나씩 보여 주고, 내가 고른 것만 설치하게 해 주는 점검 프롬프트예요.

- 사이트: https://tede.fyi/skillrx/
- 메뉴판(카탈로그): https://tede.fyi/skillrx/skills.json

## 쓰는 법
1. [PROMPT.md](PROMPT.md)의 코드 블록을 복사해요.
2. 내 AI 에이전트(클로드 코드, 코덱스, 커서 등)에 붙여넣어요.
3. 에이전트가 내 PC를 읽기만 하고 확인한 뒤, 맞는 스킬을 하나씩 보여 줘요(용도·장점, PC 구동 🟢🟡🔴, 결과물 글 링크).
4. 설치는 내가 고른 것만 해요. 마지막에 "추천 전체 설치 / 고른 것만 / 끝내기" 메뉴가 나와요.

내 PC 정보는 어디에도 보내지 않아요. 밖으로 나가는 요청은 메뉴판(skills.json) 받기 하나뿐이에요.

## 파일
| 파일 | 내용 |
|---|---|
| `PROMPT.md` | 점검 프롬프트 |
| `skills.json` | 스킬 메뉴판(설치·삭제 명령, 확인일) |
| `index.html` | tede.fyi/skillrx 페이지 |

## 라이선스
- **프롬프트·메뉴판(`PROMPT.md`, `skills.json`) 및 글**: [CC BY 4.0](LICENSE-CONTENT). 자유롭게 쓰고 고쳐도 되지만, **"스킬 처방전 (Skill Rx) by tede, https://tede.fyi/skillrx/"** 출처 표시가 필요해요.
- **페이지 코드(`index.html`)**: [MIT](LICENSE).
- 메뉴판에 나오는 각 스킬은 각 제작자의 것이에요. 여기엔 공식 링크와 설치 안내만 있고, 각 스킬의 라이선스를 따라요.

Copyright (c) 2026 tede (https://tede.fyi)

# MyTape Claude 스킨

MyTape Player Claude 앱(v2.1.0부터)의 `SKIN` 창 → **받을 수 있는 스킨**에서 바로 받는 스킨입니다.

| 누아르 마블 | 월넛 오픈릴 | 선셋 레트로 | 오로라 글라스 |
|---|---|---|---|
| ![누아르 마블](skins/noir/thumb.jpg) | ![월넛 오픈릴](skins/walnut/thumb.jpg) | ![선셋 레트로](skins/retro/thumb.jpg) | ![오로라 글라스](skins/aurora/thumb.jpg) |

## 스킨을 고치거나 더할 때

- `skins/<id>/skin.json` 하나가 스킨입니다 (`format: 3`). 사진을 쓰면 같은 폴더에 넣습니다.
- `skins.json` 목록에 한 줄을 더합니다. 이미 있는 스킨을 고쳤으면 `version` 을 1 올립니다. 앱에 "새 판"이 뜹니다.
- `bytes` 는 `files` 크기의 합입니다. 파일 이름은 영문 소문자·숫자·`-`·`_` 만 씁니다.

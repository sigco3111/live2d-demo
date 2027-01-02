# 전신 그림 관절 인형 데모 (Mbuild_Live2d)

전신 일러스트 한 장을 Live2D처럼 움직이는 웹 캐릭터로 만드는 [Mbuild_Live2d](https://github.com/junsoul1972-del/mbuild-live2d) 스킬(MIT)로 만든 데모입니다.
재료 그림은 Codex CLI 대신 이쪽 이미지 도구(image.create / image.edit)로 그렸습니다.

## 보는 법

```bash
npm install
npm run dev      # http://127.0.0.1:5199/?key=<키>
npm run build    # dist/ (vite build --base=./)
```

인물은 왼쪽 위 목록에서 고르거나 `?key=<키>`로 엽니다. 오른쪽 「움직임」 막대로 0~200% 조절, 표정이 있는 인물은 왼쪽에 표정·말하기 단추가 나옵니다.

## 인물

| 키 | 이름 | 장르 | 파츠 | 비고 |
|---|---|---|---|---|
| `test1` | 붉은 머리 모험가 | 서양 판타지 | 24 | image.create 원화 + image.edit 재료 9장 |
| `clockkeeper` | 시계탑의 태엽지기 | 스팀펑크/고딕 | 29 | 스킬 저장소의 견본(MIT) |
| `chara` | 조선풍 검객 | 동양 판타지 | 25 | 2027-01-01 추가 (image.create 원화 + image.edit 재료 9장) |
| `char-b` | SF 조종사 | SF | 23 | 2027-01-02 추가. 표정 '차가운 입'은 이미지 한도 때문에 중립 입으로 대체 |

## 검수

```bash
node check.mjs test1 clockkeeper chara char-b
```

`check/<키>_joints.jpg`(관절을 양 끝까지 보낸 확대), `check/<키>_face.jpg`(고개 좌우·깜빡임), `check/<키>_expr.jpg`(시선·표정·입)를 남기고 움직인 픽셀과 오류 수를 찍습니다.

## Linux에서 돌릴 때 (원본은 Windows 11에서만 확인됨)

RAM 2GB 환경에서 `cut.py`가 뒷머리·뒷자락 메우기까지 한 프로세스로 하면 OOM으로 죽습니다(피크 1.78GB). 두 줄만 고치면 됩니다.

1. `scripts/cut.py`의 마지막 `fill(...)` 호출을 조건부로 바꿔 메우기를 따로 돌립니다.
   ```python
   if not os.environ.get('NO_FILL'): fill(OUT, rig, C, mk, note)
   ```
   그리고 메우기만 하는 짧은 스크립트를 따로 실행합니다(`scripts/fillrun.py` 예시, `NO_FILL=1`로 cut.py 실행).
2. `scripts/back.py`의 2배 슈퍼샘플링을 1로 낮춥니다.
   ```python
   S = 1; long_ = 'rear' in P; ...
   ```

측정값: cut.py 단독 1.21GB, 메우기 1.50GB(2배일 때는 OOM), face.py 0.93GB.

윤곽 모델은 기본 `birefnet-general`(973MB)이 2GB 환경에서 OOM이라 `u2net`(176MB)으로 대체했습니다(`rembg new_session('u2net')`).

## 라이선스

- 재생기와 `clockkeeper` 견본: MIT, Copyright (c) 2026 Mbuild_Live2d contributors (원문 `LICENSE` 유지)
- `test1` 등 이 저장소에서 새로 만든 인물: 이 저장소와 같은 MIT
- Live2D는 Live2D Inc.의 상표입니다. 이 프로젝트는 Live2D Inc.와 관계가 없고 Cubism 소프트웨어나 파일 형식을 쓰지 않습니다.

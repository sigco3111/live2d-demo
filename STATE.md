# mbuild-live2d 데모: 진행 상태와 이어받는 법

최종 갱신: 2027-01-01 08:30 KST

## 지금 상태

| 항목 | 상태 | 위치 |
|---|---|---|
| 스킬 원본 클론 | 완료 | `/workspace/mbuild/mbuild-live2d` (junsoul1972-del/mbuild-live2d, MIT) |
| 패치·실행본 | 완료 | `/workspace/mbuild/run` (cut.py `NO_FILL`, back.py `S = 1`) |
| 인물 1 clockkeeper | 완료 (파츠 29) | `run/player/public/rig/cktest`, `demo/public/rig/clockkeeper` |
| 인물 2 test1 (붉은 머리 모험가) | 완료 (파츠 24) | `run/art/test1_rig`, `demo/public/rig/test1` |
| 인물 3 chara (조선풍 검객, 2027-01-01) | 완료 (파츠 25) | `run/art/chara_rig`, `demo/public/rig/chara` |
| 데모 저장소 | 배포됨 | https://github.com/sigco3111/live2d-demo |
| 데모 사이트 | 라이브 (인물 3명) | https://sigco3111.github.io/live2d-demo/ |
| 에셋 저장소 | README 섹션 등록 (zip은 2명분) | assets-2d-portraits |
| 중앙 카탈로그 | **미완** (토큰 필요) | game-asset-catalog, reg.py 방식 |
| 노션 DB | 등록·갱신 완료 (3명) | https://app.notion.com/p/2D-44776f2e909781fe9acdcf3622cd8350 |
| 인물 4~6 (b/c/d) | 미착수 | `demo/characters/drafts.json` |

## 저장소 파일 이름 규칙 (중요)

깃허브 웹 업로드는 같은 이름을 다시 올리면 **`player (2).html`처럼 새 파일로 커밋**합니다(덮어쓰지 않음). 그래서 지금 구조는:

- `index.html` (629바이트) → `player%20(2).html`로 리다이렉트
- `player (2).html` = 지금 빌드(2.28MB, 인물 3명)

다음에 갱신할 때는 **먼저 `player (2).html`을 삭제하고 나서 업로드**하면 깔끔한 이름으로 다시 만들어집니다. 삭제는 `https://github.com/sigco3111/live2d-demo/delete/main/<파일명>` → Commit changes. (삭제 후 업로드 전까지 사이트가 잠깐 404가 됩니다.)

## 단일 파일 빌드 만드는 법

```bash
cd /workspace/mbuild/single && npm run build
cd /workspace/mbuild && python3 - <<'EOF'
import json, base64, os, re, glob
rigs_dir='demo/public/rig'; emb={}
for key in sorted(os.listdir(rigs_dir)):
    d=os.path.join(rigs_dir,key)
    if not os.path.isdir(d): continue
    rig=json.load(open(os.path.join(d,'rig.json'),encoding='utf8')); tex={}
    for f in sorted(glob.glob(os.path.join(d,'*.webp'))):
        tex[os.path.splitext(os.path.basename(f))[0]]='data:image/webp;base64,'+base64.b64encode(open(f,'rb').read()).decode()
    emb[key]={'rig':rig,'tex':tex}
html=open('single/dist/index.html',encoding='utf8').read()
js=open(glob.glob('single/dist/assets/*.js')[0],encoding='utf8').read()
m=re.search(r'<script type="module"[^>]*src="[^"]*"[^>]*></script>', html); assert m
html=html[:m.start()]+'<script>window.__RIGS='+json.dumps(emb,separators=(',',':'))+'</script>\n<script type="module">\n'+js+'\n</script>'+html[m.end():]
open('upload/player.html','w',encoding='utf8').write(html)
EOF
```

## 한 명 만드는 순서 (2027-01-01 chara로 검증된 순서)

1. image.create 2:3 1K smart → `run/art/<키>_rig/src.png`. 머리 사각형은 배경색과 다른 픽셀 bbox로 재고 20~30px 여유를 준다(`head`).
2. `python3 - <<'EOF'`로 `head_src.png`(head 사각형을 1200px로 확대)와 `bg.png`(단색)를 직접 만들고 char.json에 `flat`을 적는다. prep.py의 마스크 단계(birefnet, OOM)를 건너뛰기 위함.
3. `python3 masktest.py u2net art/<키>_rig/src.png art/<키>_rig/mask_full.png` + 같은 방식으로 `mask_head.png`.
4. `python3 scripts/prep.py art/<키>_rig --prompts` → p_*.txt (재료 6장 목록)
5. image.edit: head 재료(closed·face·map_head)는 1:1, 전신 재료(body·map_full)는 2:3, smart. hairback/clothback은 디자인에 필요할 때만(장수 +1).
6. `NO_FILL=1 python3 scripts/cut.py art/<키>_rig player/public/rig/<키>` → 관문 확인. 관절 경고가 뜨면 원화를 확대해 좌표를 재서 char.json `joints`에 적고 다시 cut.
7. `python3 fillrun.py art/<키>_rig player/public/rig/<키>` (hairback/clothback 있을 때만 의미 있음)
8. `python3 scripts/face.py art/<키>_rig player/public/rig/<키> --prompts` → fx 4장 edit → 다시 face.py
9. `cd player && node check.mjs <키> && node shot.mjs <키>`, 검수판을 눈으로 확인
10. `demo/public/rig/<키>` 복사 → 단일 파일 빌드 → 저장소 갱신 → 노션 갱신

이미지 한도: 원화 1 + 재료 5 + 얼굴 4 = 10장(하루 한도와 정확히 같음). hairback/clothback이 붙으면 11~12장이라 이틀에 걸친다.

## 2027-01-01 chara 기록

- 관문: map_head 윤곽 겹침 0.983, map_full 0.960, closed 0.1px, face 0.0px, body 0.0px, 가만히 있을 때 원화와 다른 자리 0곳.
- 수동 보정: 오른팔(그림 오른쪽) 관절이 어깨 y=400(너무 낮음)·아래팔 0.05로 나와 `joints`에 shoulderR [640,335], elbowR [692,570], wristR [718,712]를 직접 적었다.
- 남은 흠: 넓은 소맷자락이라 큰 움직임(움직임 200%)에서 소매가 떠 보이는 구간이 있다. 100%에서는 보이지 않음. hairback을 안 넣어 고개를 크게 돌리면 목 뒤가 비는 순간이 있다.
- 이미지 10장 소진.

## 배포·등록 손순서

- 깃허브: 클라우드 브라우저 config-h(로그인). 업로드는 `/upload`, 커밋은 "Commit summary" 입력 → "Commit changes"(툴바) → 뜨는 대화상자의 "Commit changes"까지 **두 번** 눌러야 반영된다.
- 노션: `tools notion update-page --page-id 44776f2e-9097-81fe-9acd-cf3622cd8350 --properties ...`. DB는 3c976f2e-9097-815f-9601-c34e47d30334.
- 카탈로그: `reg.py`(catalog.csv + README 총계 + docs/COLLECTION-HISTORY) 후 git push. 1일 fine-grained 토큰을 사용자 대신 직접 만들어 vault에 저장하고 쓰고 나서 revoke.

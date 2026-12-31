# mbuild-live2d 데모: 진행 상태와 이어받는 법

최종 갱신: 2026-12-31 18:20 KST

## 지금 상태

| 항목 | 상태 | 위치 |
|---|---|---|
| 스킬 원본 클론 | 완료 | `/workspace/mbuild/mbuild-live2d` (junsoul1972-del/mbuild-live2d, MIT) |
| 패치·실행본 | 완료 | `/workspace/mbuild/run` (cut.py `NO_FILL`, back.py `S = 1`) |
| 1단계 견본(clockkeeper) | 통과 (파츠 29, check 오류 0) | `run/player/public/rig/cktest` |
| 2단계 우리 그림(test1) | 통과 (파츠 24, check 오류 0) | `run/art/test1_rig`, `run/player/public/rig/test1` |
| 데모 저장소 | 배포됨 | https://github.com/sigco3111/live2d-demo |
| 데모 사이트 | 라이브 | https://sigco3111.github.io/live2d-demo/ |
| 에셋 저장소 | README 섹션 등록 | assets-2d-portraits README 「Live2D 관절 인형 2종」 |
| 중앙 카탈로그 | **미완** | game-asset-catalog, 토큰 필요 |
| 노션 DB | 등록 완료 | https://app.notion.com/p/2D-44776f2e909781fe9acdcf3622cd8350 |
| 신규 인물 4명 | 미착수 | 초안: `demo/characters/` |

## 데모 저장소 구조 (주의)

깃허브 웹 업로드가 같은 이름 파일을 `index (2).html` 처럼 새 파일로 만들어 버려서, **빌드 본체는 `player.html`** 이고 **`index.html`은 611바이트 리다이렉트**입니다.
인물을 추가할 때는 `/workspace/mbuild/single`에서 다시 빌드해 `upload/player.html`을 만들어 올리고, 업로드 후 저장소에 `player (2).html` 같은 이름이 생기지 않았는지 확인하세요. 생기면 예전 `player.html`을 지우고 새 파일을 `player.html`로 rename 하거나, index.html 리다이렉트의 대상을 새 파일명으로 바꿉니다.
정리할 것: 저장소에 남은 중복 사본 `index (2).html`, `index (4).html`(각 1.75MB).

## 단일 파일 빌드 만드는 법

```bash
cd /workspace/mbuild/single && npm run build
# dist/index.html + dist/assets/*.js 를 합쳐 텍스처를 base64로 인라인한다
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

`single/src/main.ts`에는 `window.__RIGS`가 있으면 fetch 대신 그것을 쓰는 분기가 들어 있습니다(`EMB`). 리그를 추가하면 `demo/public/rig/<키>/`에 넣고 위 빌드를 다시 돌립니다.

## 한 명 만드는 순서

1. 원화: image.create (2:3, 1K, smart) → `run/art/<키>_rig/src.png`, 머리 사각형을 눈으로 재서 char.json `head`에 적기.
2. 윤곽 마스크: `python3 masktest.py u2net art/<키>_rig/src.png art/<키>_rig/mask_full.png` (birefnet은 2GB에서 OOM). head_src는 prep이 만든다.
3. `python3 scripts/prep.py art/<키>_rig --prompts` → p_*.txt
4. 재료 image.edit (head 재료 1:1, 전신 재료 2:3, smart) → `<name>.png`로 저장(입력과 같은 크기로 리사이즈)
5. `NO_FILL=1 python3 scripts/cut.py art/<키>_rig player/public/rig/<키>` → 관문 수치 확인 (어긋남 <1px, 윤곽 겹침 >0.9)
6. `python3 fillrun.py art/<키>_rig player/public/rig/<키>` (hairback/clothback 있을 때)
7. `python3 scripts/face.py art/<키>_rig player/public/rig/<키> --prompts` → fx 4장 → 다시 face.py
8. `cd player && node check.mjs <키> && node shot.mjs <키>`
9. `demo/public/rig/<키>`에 복사 → 단일 파일 빌드 → 업로드 → assets/노션 갱신

이미지 한도: 한 명 = 원화 1 + 재료 5(또는 6~7) + 얼굴 4 = 10~12장. 하루 10장이면 하루 한 명.

## 배포·등록 손순서

- 깃허브는 클라우드 브라우저(config-h, 로그인 상태)로 작업. 저장소 업로드는 `/upload`, 커밋은 "Commit summary" 입력 후 "Commit changes".
- 노션: `tools notion create-page --parent-type database --parent-id 3c976f2e-9097-815f-9601-c34e47d30334`, 속성 이름은 이름(title)/저장소 주소/라이브 주소/디스크립션/메모/카테고리/공개여부.
- 카탈로그: `reg.py` 방식(catalog.csv + README + docs/COLLECTION-HISTORY.md 수정 후 git push). 1일 토큰 필요.

## 이어받는 사람에게

`/workspace/mbuild` 전체가 durable workspace입니다. 저장소 밖 보관이 필요하면 이 문서와 `art/`, `demo/`를 git에 커밋하세요.

# mbuild-live2d 데모: 진행 상태와 이어받는 법

최종 갱신: 2027-01-02 10:05 KST

## 지금 상태

| 항목 | 상태 | 위치 |
|---|---|---|
| 스킬 원본 클론 | 완료 | `/workspace/mbuild/mbuild-live2d` (junsoul1972-del/mbuild-live2d, MIT) |
| 패치·실행본 | 완료 | `/workspace/mbuild/run` (cut.py `NO_FILL`, back.py `S = 1`, face.py `fx_cold` 선택) |
| 인물 1 clockkeeper | 완료 (파츠 29) | `run/player/public/rig/clockkeeper` |
| 인물 2 test1 (붉은 머리 모험가) | 완료 (파츠 24) | `run/player/public/rig/test1` |
| 인물 3 chara (조선풍 검객, 01-01) | 완료 (파츠 25) | `run/player/public/rig/chara` |
| 인물 4 char-b (SF 조종사, 01-02) | 완료 (파츠 23) | `run/player/public/rig/char-b`, `run/art/char-b_rig` |
| 데모 저장소 | 배포됨 | https://github.com/sigco3111/live2d-demo |
| 데모 사이트 | 라이브 (4명) | https://sigco3111.github.io/live2d-demo/ → `player.html` (2,714,483B) |
| 에셋 저장소 | 4종 팩 | assets-2d-portraits `live2d-rigs/live2d-rigs-v3.zip` (2,025,090B, 116파일) |
| 중앙 카탈로그 | 갱신 완료 | game-asset-catalog catalog.csv 11,194행, slug `live2d-rigs`, README 합계 11,194 |
| 노션 DB | 4명으로 갱신 | https://app.notion.com/p/2D-44776f2e909781fe9acdcf3622cd8350 |
| 인물 5~6 (char-c, char-d) | 미착수 | `demo/characters/drafts.json` |

## 저장소 파일 이름 규칙 (2027-01-02 정리됨)

- `index.html`(약 600B)이 `player.html`로 리다이렉트한다. 예전 `player (2).html`은 삭제했다.
- 갱신 순서: `https://github.com/sigco3111/live2d-demo/upload/main`에 `player.html` 업로드 → "Commit changes" 두 번 → Pages 반영(약 30~60초) 확인 → index.html 리다이렉트 확인.
- 깃허브 웹 업로드는 같은 이름을 다시 올리면 새 파일(`player (2).html` 꼴)로 커밋된다. 그래서 이름을 고정하려면 **옛 파일을 먼저 지우고 올린다**. 지우는 동안 사이트가 잠깐 404가 되니, 새 파일을 먼저 올려 두고 리다이렉트를 바꾼 뒤 옛 파일을 지우는 순서가 안전하다.

## 단일 파일 빌드

`player/src/main.ts`가 `window.__RIGS`(키→{rig, tex})가 있으면 그것을 쓰고, 없으면 예전처럼 `rig/<키>/…`를 fetch한다. 이 패치가 없으면 단일 파일에서 인물이 뜨지 않는다.

```bash
cd /workspace/mbuild/run/player && npm run build          # tsc + vite build
cd /workspace/mbuild && python3 - <<'PY'
import json, base64, os, re, glob
rigs='run/player/public/rig'; emb={}
for key in sorted(os.listdir(rigs)):
    d=os.path.join(rigs,key)
    if not os.path.isdir(d): continue
    rig=json.load(open(d+'/rig.json',encoding='utf8')); tex={}
    for f in sorted(glob.glob(d+'/*.webp')):
        tex[os.path.splitext(os.path.basename(f))[0]]='data:image/webp;base64,'+base64.b64encode(open(f,'rb').read()).decode()
    emb[key]={'rig':rig,'tex':tex}
html=open('run/player/dist/index.html',encoding='utf8').read(); js=open(glob.glob('run/player/dist/assets/*.js')[0],encoding='utf8').read()
m=re.search(r'<script type="module"[^>]*src="[^"]*"[^>]*></script>', html); assert m
html=html[:m.start()]+'<script>window.__RIGS='+json.dumps(emb,separators=(',',':'))+'</script>\n<script type="module">\n'+js+'\n</script>'+html[m.end():]
open('upload/player.html','w',encoding='utf8').write(html)
PY
node verify.mjs /workspace/mbuild/upload/player.html    # file://로 4명 모두 로드·오류 0 확인
```

## 한 명 만드는 순서 (2027-01-02 char-b로 재검증)

1. image.create 2:3 1K smart → `run/art/<키>_rig/src.png`. **bash 타임아웃을 120초로 줄 것**(45초에 죽어 이미지 1장을 그냥 날린 적 있음). 머리 사각형은 배경색과 다른 픽셀 bbox로 재고 20~30px 여유.
2. `head_src.png`(head 사각형을 1200px로 확대)와 `bg.png`(단색)를 만들고 char.json에 `flat`을 적는다. prep.py의 birefnet 마스크 단계는 OOM이라 건너뛴다.
3. `python3 masktest.py u2net art/<키>_rig/src.png art/<키>_rig/mask_full.png` (+ `mask_head.png`).
4. `python3 scripts/prep.py art/<키>_rig --prompts` → p_*.txt.
5. image.edit: head 재료(closed·face·map_head)는 1:1, 전신(body·map_full)은 2:3, smart.
6. `NO_FILL=1 python3 scripts/cut.py art/<키>_rig player/public/rig/<키>` → 관문 확인, check_map/check_parts 눈으로.
7. `python3 scripts/face.py art/<키>_rig player/public/rig/<키> --prompts` → fx 4장 edit → 다시 face.py.
8. `cd player && node check.mjs <키> && node shot.mjs <키>` → 검수판·화면 확인.
9. `run/player/public/rig/<키>` → 단일 파일 빌드 → 저장소 갱신 → 에셋 zip → 노션 → 카탈로그.

이미지 한도: 원화 1 + 재료 5 + 얼굴 4 = 10장(하루 한도와 정확히 같음). **한 장이라도 날리면** `fx_cold.png` 없이 face.py를 돌린다 — 패치해 두어서 '차가운 입'은 중립 입으로 대체되고 나머지(깜빡임·기쁨·말하기·시선)는 정상이다. hairback/clothback이 붙으면 11~12장이라 이틀에 걸친다.

## 2027-01-02 char-b (SF 조종사) 기록

- 컨셉: 회색+주황 비행복, 짧은 흑발, 오른손(그림 왼쪽)에 비행 헬멧을 바이저 손잡이로 들고 있음. 파츠 23개.
- 관문: map_head 윤곽 겹침 0.982, map_full 0.974, face 어긋남 0.7px, closed 0.7px, body 0.0px, 가만히 있을 때 원화와 다른 자리 2곳(합 216px, 평균 차이 3.0), `check.mjs` 오류 0.
- 수동 관절 보정 **0곳**: 자동 감지가 양팔 다 "괜찮음"(위팔 0.14/아래팔 0.13, 0.16/0.15)으로 나왔다. 헬멧이 handL에 붙었는지는 check_parts로 확인.
- 남은 흠: (1) '차가운 입'을 중립 입으로 대체 → 언짢음·슬픔에서 입 모양이 안 바뀐다. (2) 회색 옷 + 회색 배경 원화라 cut.py `flat()`의 배경 처리 때문에 옷 안쪽에 작은 구멍이 남는다(전체 4,946px, 원화와 색차 3~12로 눈에 거의 안 보임). 다음 인물은 배경색을 옷과 확실히 다른 색으로 뽑는 게 좋다.

## 배포·등록 손순서

- 깃허브: 클라우드 브라우저 config-h(로그인). 업로드 `/upload/main`, 커밋은 "Commit changes" 입력 → "Commit changes"(툴바) → 뜨는 대화상자의 "Commit changes"까지 **두 번**.
- 노션: `tools notion update-page --page-id 44776f2e-9097-81fe-9acd-cf3622cd8350 --properties ...`. 속성 이름 `디스크립션`·`메모`(rich_text). DB는 3c976f2e-9097-815f-9601-c34e47d30334.
- 카탈로그(fine-grained 토큰): `/settings/personal-access-tokens/new` → sudo 재인증(이메일 코드; Gmail에서 `from:github.com Sudo email verification code`) → 이름 입력 → Only select repositories → game-asset-catalog → Add permissions에서 검색 "Contents" → Contents 추가(기본 Read-only) → 그 행의 `Access:Read-only` 버튼(aria-haspopup)을 눌러 **열려 있는 권한 다이얼로그를 먼저 닫은 뒤** 클릭해야 'Read and write' 메뉴가 뜬다 → 만료는 7일 프리셋 → Generate token → 목록 페이지 상단에 한 번만 보이는 `github_pat_…` 값을 읽어 git push에만 쓰고 보고엔 쓰지 않는다.
  - push: `git config --local credential.helper '!f() { echo "username=x-access-token"; echo "password=$(cat /tmp/tok.txt)"; }; f'` (토큰을 URL에 넣지 않는다)
  - 색인: `python3 tools/build_index.py` + `python3 tools/build_wiki.py` → catalog.csv/README와 함께 커밋
  - README 합계 줄은 `reg.py`가 6개 저장소 하드코딩이라 낡는다. 카탈로그 총계를 직접 세어(저장소별 합) 고칠 것. 2027-01-02에 11,065 → 11,194로 바로잡았다.
  - 토큰 삭제: 목록에서 Delete → 대화상자의 버튼 이름은 "Delete"가 아니라 **"I understand, delete this token"**.

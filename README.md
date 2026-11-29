# logic-vc.github.io

도메인 맨 위에 있어야 하는 파일만 둔다.

- `.well-known/assetlinks.json` — 숨결 안드로이드 앱(`com.vocallogic.sumgyeol`)과 `logic-vc.github.io` 연결 확인용. 지문은 Play Console > 앱 서명 키 + 기존 업로드 키.
- `.nojekyll` — 점으로 시작하는 폴더(`.well-known`)가 빠지지 않게.

각 앱 페이지는 자기 저장소(`/breath-20/` 등)에 있다.

예외: 앱 저장소가 비공개라 공개 페이지를 둘 곳이 없는 앱은 여기 폴더로 둔다.
- `vocal-campus/privacy/` — 보컬캠퍼스(`com.vocallogic.vocalroom109`) 개인정보처리방침. 원본은 앱 저장소 `docs/privacy/index.html` — 고칠 때는 원본을 고치고 이곳에 복사한다.

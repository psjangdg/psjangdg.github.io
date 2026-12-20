# psjangdg.github.io 루트 Pages 저장소 (AdSense 사이트 확인용)

Google AdSense는 사이트를 `psjangdg.github.io` 도메인 루트(`https://psjangdg.github.io/`)에서 확인합니다.
현재 사이트는 프로젝트 저장소 `ssum-japanese`의 하위 경로(`/ssum-japanese/`)에만 있어서
루트가 404이므로, AdSense 사이트 확인(코드 스니펫/메타 태그/ads.txt)이 실패합니다.

## 사용 방법 (선택 — 사용자 승인 후)
1. GitHub에서 공개 저장소 `psjangdg/psjangdg.github.io` 를 새로 만든다.
2. 이 폴더의 `index.html`, `ads.txt` 두 파일을 저장소 루트에 올린다.
   - `index.html`: `https://psjangdg.github.io/` 를 `/ssum-japanese/` 로 즉시 리디렉션 + AdSense 스크립트/메타 태그 포함
   - `ads.txt`: `google.com, pub-7383660614927132, DIRECT, f08c47fec0942fa0`
3. 저장소 Settings → Pages → Source: Deploy from a branch → `main` / `/ (root)` 저장.
4. 1~2분 뒤 https://psjangdg.github.io/ 와 https://psjangdg.github.io/ads.txt 가 200인지 확인.
5. AdSense(happy.ao.lee@gmail.com, pub-7383660614927132) → 사이트 → psjangdg.github.io → 코드 스니펫 방식으로 "확인" → 통과되면 "검토 요청".

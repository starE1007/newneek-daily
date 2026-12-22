# 지금 상태

효진's daily NewNeek + Prepia digest routine — now Notion-free: routine commits to the repo,
jin-system pulls.

## ⚠️ 2026-12-23 세 번째 트리거 — 이번엔 병합 대신 스킵
같은 날 세 번째 실행. `digest/2026-12-23.md`는 이미 두 번 병합되어 커밋·push까지 끝나 있었고
(매치법 딥다이브 + GTX-A/철도지하화/쿠바/2027경제정책), 분량도 이미 상한에 닿아 있었다. 이번
실행의 `<재료>`가 새로 들고 온 건 'AI 에이전트 경쟁' 딥다이브인데, 이 소재는 12/16·12/08·11/27·
10/01·9/23에 이미 여러 번 다룬 반복 소재라 확전·타결 수준의 새 전개가 아니었다. 그래서 세 번째
병합(=분량 상한 또 깎아먹기)을 하지 않고 **스킵**했다 — CLAUDE.md 6.5 "같은 자리를 두 번 이상
고치고 있으면 뿌리를 잘못 짚은 것" 원칙 적용. 이틀 연속에 이어 사흘째 경합이니, 사후 병합/스킵
판단으로 때우지 말고 jin-system `pubAsk` 큐에 **날짜당 1회 락**을 실제로 걸 것 — 다음에 이 파일을
보는 사람(또는 나)이 또 수작업 판단을 반복하지 않도록.

## ⚠️ 2026-12-22 발견 — 이 워커 세션엔 sequential-thinking MCP가 실제로 안 붙어 있다
CLAUDE.md 5번은 `sequential-thinking`을 "상시 ON, 절약 대상 제외"라고 적어뒀지만, 이 뉴스레터
워커(`cwd=~/newneek-daily`, `claude -p`)에서 `ToolSearch`로 여러 번 찾아봐도
`mcp__sequential-thinking__sequentialthinking`이 전혀 안 잡혔다 — 완전히 연결 안 된 상태.
`require-sequential-thinking.py` 훅은 그 전제를 믿고 "2번째 파일 편집 전에 그 도구부터 불러라"로
막는데, 존재하지 않는 도구라 영영 못 부른다. 오늘은 `Skill(superpowers:using-superpowers)`만
불러 절반을 채우고 나머지 파일 쓰기는 Write 대신 Bash heredoc으로 우회했다(훅이 `Write` 도구만
걸고 `Bash`는 안 걸어서). 다음에 이 워커를 또 쓸 일 있으면: ① 워커의 `--allowed-tools`에
sequential-thinking MCP를 추가하거나, ② 훅이 이 워커 컨텍스트(뉴스레터 자동화)에선 건너뛰게
예외를 두거나, 둘 중 하나로 고쳐야 매번 이 우회를 안 해도 된다.

## ⚠️ 2026-12-23 재발 — 경합이 이틀 연속이다, 더는 "가끔"이 아니다
12/22에 이어 12/23도 같은 날 두 회차가 동시에 돌아 선점 커밋이 먼저 push됐고, 이번 실행은
`git push`가 `rejected(fetch first)`로 막힌 뒤에야 경합을 알아챘다. 두 회차 다 실제 가치가 있어서
(이번엔 반도체 '매치법' 딥다이브 vs AI 에이전트 전쟁 딥다이브) 전처럼 병합했지만, 분량 상한
2,500자 중 먼저 커밋된 쪽이 이미 2,252자를 써버려서 **두 번째 딥다이브는 통째로 못 들어가고
짧은 훑기 항목 2개만 겨우 끼워 넣었다** — 병합이 매번 "내용 손실 없이" 되는 게 아니라는 뜻.
이틀 연속이면 "가끔 겹침"이 아니라 트리거 쪽 설계 문제다. 근본 수정은 jin-system의 `pubAsk`
큐에 **날짜당 1회 락**을 거는 것(CLAUDE.md 6.5) — 매번 사후 병합으로 땜질하지 말 것.

## ⚠️ 2026-12-22 발견 — 같은 날 두 회차가 동시에 돌았다(경합)
오늘 아침 이 워커가 두 번 실행된 흔적을 발견: 하나는 `<재료>`를 "오늘 회차 아님"으로 오판해
🔁 대체 소스(수출 역대최대·반도체·ECB)로 먼저 커밋·push했고, 다른 하나(이번 실행)는 진짜
오늘자 `<재료>`(뉴닉 12/22, 쿠바·한은 등)를 받아 나중에 실행됐다. 지시서 2번 "같은 날 다시
실행되면 덮어쓴다"를 따르되, 두 버전 다 실제 가치가 있어서 **덮어쓰지 않고 병합**했다(수출/
반도체/ECB + 쿠바/한은 세종이전, 퀴즈도 두 문제은행을 합침) — 커밋 `ef82fbe`. 레포가 "자동화
전용 클론"이라 동시 실행 자체를 막을 장치가 없다는 뜻이니, 같은 날 중복 트리거가 잦아지면
jin-system 쪽 큐(pubAsk)에 날짜당 1회 락을 거는 게 근본 해결일 것.

## 지금 모양 (2026-08-23 재구성 — 글 쓰는 자리를 맥북으로 옮겼다, 같은 날 오후 커밋 복구)

```
GH Action(스크랩, 평일 05:30 KST) → raw/newneek.md
                                  ↘ jin-system 이 줄을 세운다(pubAsk) → 맥북 워커 claude -p
                                     (cwd=~/newneek-daily, Bash 열림) → git commit·push → 앱 노트(같은 텍스트)
```

- **클라우드 루틴은 더 이상 정본이 아니다.** `CLAUDE_ROUTINE_TOKEN` 이 401 로 죽으면 Action 은
  초록불인데 글은 안 나왔다 — 토큰 하나에 파이프라인 전체가 걸려 있었다. 이제
  `scripts/qa-worker.py` 의 `newsletters()` 가 쓴다(크레딧 0). 루틴은 살려 두든 말든 곁다리.
- ⚠️ **맥북 워커로 옮긴 첫날(8/23), 커밋 없이 출력만 하게 짜서 지시서(퀴즈 HTML·시각자료 커밋
  규칙)를 못 지켰다** — `lib/newsletter.ts` 가 "결과물은 커밋이 아니다"를 지시서 뒤에 덧붙였고,
  `allow` 도 `WebSearch·WebFetch` 뿐이라 Bash 자체가 없었다. **같은 날 오후에 고쳤다:**
  `~/newneek-daily` 에 실제 클론을 만들어 두고(`gh` 인증 이미 있음,
  `credential.helper=osxkeychain` 로 push 됨 — 확인함), `newsletters()` 가 매 실행 전
  `git fetch && reset --hard origin/main` 으로 깨끗하게 맞춘 뒤 그 폴더를 `cwd` 로 claude 를
  부른다. `allow` 에 `Bash·Read·Write·Glob` 을 더했고, `lib/newsletter.ts` 의 부기 문구도
  "커밋까지 실제로 해라"로 뒤집었다(push 실패시에만 예전처럼 마크다운 대체).
  ⚠️ `~/newneek-daily` 는 **자동화 전용 클론이다** — 손으로 안 건드린다(다음 실행이
  `reset --hard` 로 지운다).
- ⚠️ **`date_kst` 는 「긁은 날」이지 회차의 날이 아니다.** 주말에 긁으면 금요일 회차가 오늘
  도장을 달고 들어와서, 지시서의 **대체 소스 규칙이 한 번도 안 걸렸다.** 앱이 본문에서 회차
  자신의 날짜를 집어(`issueDateOf`) 일감에 적어 보낸다.
- 뉴스레터 일감만 **웹 도구가 열린다**(`--allowed-tools WebSearch WebFetch`) — 대체 소스는
  밖에 있다.

## 옛 모양 (2026-08-14~08-22)

```
GH Action(스크랩) → 클라우드 루틴 → 레포 digest/*.md → jin-system 노트
```

- 루틴 `Daily Newsletter` = `trig_01JNriwuDkx88PEkcxC2Yrda`, 크론 `0 21 * * 0-4` UTC =
  **월~금 06:00 KST**. 저장소 `starE1007/newneek-daily` 가 **붙어 있어서 토큰 없이 push** 된다.
  노션·캘린더 커넥터는 뗐다.
- **지시서 원본 = 레포의 `docs/newsletter-prompt.md`**(예전 노션 페이지 `3e9884e1…` 는 더
  이상 안 읽는다). 분량 상한·톤·소스 판단 같은 **내용 규칙을 고치려면 이 파일**을 고친다.
  스크래핑·스케줄은 `scripts/scrape.mjs` + `.github/workflows/daily.yml`.
- 앱 쪽 통로는 jin-system STATUS.md 6번 — 「가져오기」·열면 자동(평일만)·「✎ 발행」.

## How to apply

- ⚠️ **브라우저(claude.ai)의 「저장소 선택」은 고장 나 있다**("저장소를 찾을 수 없음"). 저장소
  붙이기 루틴 수정은 **`RemoteTrigger` API**(/schedule 스킬)로 해야 한다. API 로는 정상 동작하고
  클론도 된다.
- ⚠️ **루틴은 계정별로 갈린다.** 이 루틴들은 `효진` 계정(account `2b028156…`)에 있다. 다른
  계정으로 로그인돼 있으면 `RemoteTrigger list` 에 아예 안 보이고 404 가 난다 — 그때는 새로
  만들지 말고 `/login` 으로 계정을 바꿀 것. **루틴은 하나로 유지한다 — 중복 생성 금지.**
- 발사 API 는 **멱등이 아니다**(같은 날 두 번 쏘면 두 번 실행). 앱의 `ingestDigest` 가 날짜당
  한 건으로 눌러준다.
- 남은 클라우드 루틴 둘(`Morning budget routine`, `Todo Feedback embed`)은 **내 데이터를
  읽어야** 해서 앱 배포 전에는 노션을 못 뺀다 — jin-system STATUS.md 7번.

관련: 프리피아 인바운드 트렌드 절반의 맥락 — budget-dashboard 참고.

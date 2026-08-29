# wezmux

> Windows에서 **진짜 tmux**를 WezTerm 안에 올려 주는 부트스트랩.

`tmux new -s`, `tmux attach -t`, `Ctrl+B → D`. 리눅스에서 쓰던 그대로.

---

## ⚠️ 현재 상태: 설계 단계 (동작하는 코드 없음)

이 저장소에는 아직 설치 스크립트가 없습니다. **요구사항 확정이 끝났고, 핵심 전제를 검증하는 단계**입니다.

| 단계 | 상태 |
|---|---|
| 요구사항 명세 | ✅ 완료 |
| SPIKE-1 (세션 지속성 검증) | 🔲 **진행 대기 — 블로킹** |
| SPIKE-2 (네이티브 콘솔 앱 호환) | 🔲 대기 |
| SPIKE-3 (WezTerm 키 통과) | 🔲 대기 |
| 부트스트랩 스크립트 | 🔲 미착수 |

SPIKE-1의 결과에 따라 설계가 크게 바뀌거나 프로젝트 방향 자체가 재검토될 수 있습니다.

---

## 왜 만드는가

출발점은 *"Windows는 tmux를 설치할 수 없다"* 였지만, **이 전제는 사실이 아닙니다.**

| 경로 | 가능 여부 |
|---|---|
| MSYS2 / Cygwin 네이티브 tmux | 가능 (`pacman -S tmux`, WSL 불필요) |
| WSL2 내부 tmux | 가능 |
| 순수 Win32 (cmd.exe/PowerShell 위) tmux | 불가 — POSIX PTY·fork() 의존 |

그래서 실제 문제는 **불가능**이 아니라 **마찰**입니다. 설치 경로가 잘 알려져 있지 않고, 여러 단계를 수동으로 밟아야 하고, 설정을 직접 맞춰야 합니다.

wezmux는 그 마찰만 없앱니다. 멀티플렉서를 새로 만들지 않고, **이미 존재하는 tmux를 올바르게 설치·설정하는 배관 작업**만 합니다.

## wezmux가 아닌 것

- ❌ tmux 재구현이 아닙니다
- ❌ tmux 흉내를 내는 키바인딩 레이어가 아닙니다
- ❌ 새로운 터미널 에뮬레이터가 아닙니다

**MSYS2가 제공하는 업스트림 tmux 바이너리 그대로**를 씁니다. 따라서 기존 `.tmux.conf`가 수정 없이 동작하고, 근육기억이 그대로 통하며, **SSH로 리눅스 서버에 붙었을 때도 로컬과 조작이 동일**합니다. 마지막 항목이 재구현물로는 원리적으로 얻을 수 없는 부분이고, 이 프로젝트의 존재 이유입니다.

## 계획된 동작

```
setup.cmd
  ├─ WezTerm 설치        (winget install wez.wezterm)
  ├─ MSYS2 설치          (winget install MSYS2.MSYS2)
  ├─ tmux + 기본 도구 설치 (pacman -S --needed tmux git openssh winpty)
  ├─ .wezterm.lua 설정 주입  (덮어쓰지 않고 모듈 require 한 줄 추가)
  └─ .tmux.conf 기본값 제공  (기존 파일은 백업)
```

설계 원칙:

- **멱등성** — 여러 번 실행해도 안전
- **비파괴** — 기존 설정을 덮어쓰지 않고 백업 후 병합
- **조용한 실패 금지** — winget 부재, 권한 부족, 백신 차단 시 원인과 다음 조치를 명확히 안내

## 목표 환경

- Windows 11 (Windows 10은 베스트 에포트 — winget 부재 가능성)
- WezTerm (고정)
- MSYS2 네이티브 tmux (WSL2 미사용)

## 문서

| 문서 | 내용 |
|---|---|
| [요구사항 명세](requirements/wezmux-requirements.md) | 목표/비목표, 확정 결정사항, 기능 요구사항, 성공 기준, 리스크 레지스터 |
| [SPIKE-1 검증 절차](spikes/spike-1-session-persistence.md) | 세션 지속성 실측 절차 — 현재 최우선 과제 |

## 유사 프로젝트

[**pmux**](https://github.com/pirogom/pmux) — 같은 불편함에서 출발했지만 정반대 방향으로 간 프로젝트입니다. Go + Wails + ConPTY 기반의 **독립 GUI 멀티플렉서**로, tmux를 재구현하는 대신 Windows 네이티브 방식으로 다시 설계했습니다.

**tmux 명령어나 `.tmux.conf` 호환이 필요 없고 GUI 조작이 편하다면 pmux가 더 나은 선택일 수 있습니다.** 두 프로젝트는 서로 다른 사용자층을 겨냥합니다. 자세한 비교는 [요구사항 명세 9절](requirements/wezmux-requirements.md#9-유사-프로젝트-분석--pmux)에 있습니다.

## 로드맵

- [ ] SPIKE-1 — 세션 지속성 실측 (블로킹)
- [ ] SPIKE-2 — 네이티브 Windows 콘솔 앱 호환성
- [ ] SPIKE-3 — WezTerm `Ctrl+B` 키 통과
- [ ] `setup.cmd` / `setup.ps1` 구현
- [ ] `wezmux.lua` / `tmux.conf` 기본 설정
- [ ] 트러블슈팅 문서 (백신·프록시·권한·경로 상호운용)
- [ ] CI (msys2/setup-msys2 기반 tmux 계층 테스트)
- [ ] English README

## 라이선스

MIT — [LICENSE](LICENSE)

tmux, MSYS2, WezTerm은 각자의 라이선스를 따르는 별개 프로젝트입니다. wezmux는 이들을 재배포하지 않고 공식 배포 경로(winget, pacman)를 통해 설치합니다.

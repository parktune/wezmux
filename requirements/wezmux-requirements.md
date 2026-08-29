# wezmux — 요구사항 명세서

| 항목 | 값 |
|---|---|
| 프로젝트명 | **wezmux** |
| 문서 버전 | v0.1 (draft) |
| 작성일 | 2026-08-29 |
| 상태 | 요구사항 확정 / 선행 검증 대기 |
| 라이선스(예정) | MIT |
| 배포 | 공개 오픈소스 (GitHub) |

---

## 1. 한 줄 정의

> Windows 사용자가 저장소를 clone하고 스크립트 하나만 실행하면, WezTerm 안에서 **리눅스와 완전히 동일한 진짜 tmux**를 쓸 수 있게 해 주는 부트스트랩 프로젝트.

wezmux는 **멀티플렉서를 만들지 않는다.** 이미 존재하는 tmux를 Windows에 올바르게 설치·설정하는 배관(plumbing) 작업만 한다.

---

## 2. 배경 및 문제 정의

### 2.1 최초 전제와 그 정정

프로젝트의 출발점은 *"Windows는 tmux를 설치할 수 없다"* 였으나, **이 전제는 사실이 아니다.**

| 경로 | 가능 여부 | 비고 |
|---|---|---|
| MSYS2 / Cygwin 네이티브 tmux | 가능 | `pacman -S tmux`. WSL 불필요 |
| WSL2 내부 tmux | 가능 | 완전한 리눅스 tmux |
| 순수 Win32 (cmd.exe/PowerShell 위) tmux | 불가 | POSIX PTY·fork() 의존 |

따라서 실제 문제는 **"설치가 불가능하다"가 아니라 "설치 경로가 알려져 있지 않고, 여러 단계를 수동으로 밟아야 하며, 설정을 직접 맞춰야 한다"** 이다.

wezmux가 해결하는 것은 **기술적 불가능이 아니라 진입 마찰(friction)** 이다. 이 재정의로 프로젝트 난이도가 "새 기술 개발"에서 "검증된 조합의 자동화"로 한 단계 내려갔다.

### 2.2 왜 tmux 재구현이 아니라 진짜 tmux인가

사용자가 tmux를 고집하는 이유는 기능이 아니라 **호환성**이다.

- 기존 `.tmux.conf`가 수정 없이 그대로 동작해야 한다
- `Ctrl+B` 기반 근육기억이 그대로 통해야 한다
- **SSH로 리눅스 서버에 접속했을 때 로컬과 원격의 조작이 동일해야 한다** (핵심)

이 세 가지는 tmux 재구현물로는 원리적으로 충족할 수 없다. → 3.2절 비목표, 9절 유사 프로젝트 분석 참조.

---

## 3. 목표 / 비목표

### 3.1 목표 (In Scope)

| ID | 목표 |
|---|---|
| G-1 | 깨끗한 Windows 11에서 스크립트 1회 실행으로 tmux 사용 가능 상태 도달 |
| G-2 | `tmux new -s`, `tmux attach -t`, `Ctrl+B D` 등 표준 tmux 조작 100% 동작 |
| G-3 | WezTerm 창을 완전히 닫아도 세션이 살아있고, 재실행 후 재부착 가능 |
| G-4 | 기존 사용자 설정(`.wezterm.lua`, `.tmux.conf`)을 파괴하지 않음 |
| G-5 | 스크립트를 여러 번 실행해도 안전 (멱등성) |
| G-6 | 설치 실패 시 원인과 다음 조치를 사용자가 이해할 수 있게 안내 |

### 3.2 비목표 (Out of Scope)

| ID | 비목표 | 근거 |
|---|---|---|
| NG-1 | 재부팅 후 세션 복원 | 창 닫기까지만 유지하기로 결정. 난이도 급상승 대비 효용 낮음 |
| NG-2 | WezTerm 외 터미널 지원 (Windows Terminal 등) | 검증 매트릭스 2배. 범위 축소로 완성도 확보 |
| NG-3 | WSL2 설치 경로 | MSYS2 단일 경로로 확정 |
| NG-4 | tmux 바이너리 재배포 | winget/pacman 경유. GPL 재배포 의무 회피 |
| NG-5 | 자체 멀티플렉서 구현 | 진짜 tmux를 쓰는 것이 프로젝트의 존재 이유 |
| NG-6 | Windows 10 구버전 공식 지원 | winget 부재 가능성. 베스트 에포트로만 |

---

## 4. 확정 결정사항

요구사항 명확화 과정(2026-08-29)에서 확정된 사항.

| # | 질문 | 결정 | 탈락한 대안 |
|---|---|---|---|
| D-1 | tmux 실체 | **진짜 tmux (MSYS2 네이티브)** | WSL2 / WezTerm 멀티플렉서 에뮬레이션 |
| D-2 | MSYS2 조달 방식 | **winget 정식 설치** | 바이너리 번들 / Git for Windows 재활용 / 설치 가정 |
| D-3 | 세션 지속 범위 | **터미널 창 닫아도 유지** | 재부팅 후 유지 / 같은 창 안에서만 |
| D-4 | 배포 형태 | **범용성 우선** → `.cmd` 런처 + PowerShell 본체 | Scoop 패키지 / 설치 exe |
| D-5 | 터미널 | **WezTerm 고정** | WT 병행 지원 / 터미널 무관 |
| D-6 | 설치 책임 범위 | **WezTerm + MSYS2/tmux + `.wezterm.lua` + `.tmux.conf` 전부** | 부분 책임 |
| D-7 | 대상 사용자 | **불특정 공개 사용자** | 사내 / 개인 dotfiles |
| D-8 | pane 내부 워크로드 | `git`, `ssh`, `grep`, `cd`, `ls`, `python` | — |

---

## 5. 기능 요구사항

### 5.1 부트스트랩 (FR-1xx)

| ID | 요구사항 | 우선순위 |
|---|---|---|
| FR-101 | `setup.cmd` 더블클릭 또는 실행 시 전체 설치가 진행된다 | Must |
| FR-102 | `setup.cmd`는 얇은 런처이며, 실제 로직은 `setup.ps1`에 둔다 | Must |
| FR-103 | PowerShell ExecutionPolicy를 `-ExecutionPolicy Bypass`로 우회하되 시스템 정책은 변경하지 않는다 | Must |
| FR-104 | WezTerm 미설치 시 `winget install wez.wezterm`으로 설치한다 | Must |
| FR-105 | MSYS2 미설치 시 `winget install MSYS2.MSYS2`로 설치한다 | Must |
| FR-106 | MSYS2 내부에서 `pacman -S --needed tmux` 및 기본 도구 셋을 설치한다 | Must |
| FR-107 | 이미 설치된 구성요소는 건너뛴다 (멱등성) | Must |
| FR-108 | 각 단계의 진행 상황과 결과를 사용자에게 표시한다 | Must |
| FR-109 | 관리자 권한이 필요한 시점을 사전에 고지한다 | Should |
| FR-110 | `--dry-run` 옵션으로 실제 변경 없이 계획만 출력한다 | Could |
| FR-111 | 언인스톨 스크립트를 제공한다 | Could |

**기본 도구 셋 (FR-106 상세)**: `tmux`, `git`, `openssh`, `winpty`, `python`

→ `python`은 열린 이슈. 11.1절 참조.

### 5.2 설정 주입 (FR-2xx)

| ID | 요구사항 | 우선순위 |
|---|---|---|
| FR-201 | `.wezterm.lua`의 `default_prog`를 MSYS2 bash로 설정한다 | Must |
| FR-202 | 기존 `.wezterm.lua`가 있으면 타임스탬프 백업 후 진행한다 | Must |
| FR-203 | 기존 설정을 덮어쓰지 않고 **모듈 방식으로 병합**한다 (아래 참조) | Must |
| FR-204 | `.tmux.conf` 기본값을 제공한다 (Ctrl+B 리더, 마우스, 256색, 클립보드 연동) | Must |
| FR-205 | 기존 `.tmux.conf`가 있으면 백업 후 사용자에게 선택권을 준다 | Must |
| FR-206 | WezTerm이 `Ctrl+B`를 가로채지 않고 tmux로 통과시키는지 보장한다 | Must |

**FR-203 병합 전략**

WezTerm 설정은 Lua이므로 선언적 병합이 어렵다. 전체를 덮어쓰는 대신 다음을 따른다.

1. wezmux 설정을 `~/.config/wezterm/wezmux.lua` 독립 모듈로 배치
2. 기존 `.wezterm.lua`에 `require("wezmux")` **한 줄만** 추가
3. `.wezterm.lua`가 없을 때만 최소 템플릿을 생성

### 5.3 세션 지속성 (FR-3xx)

| ID | 요구사항 | 우선순위 |
|---|---|---|
| FR-301 | WezTerm 창을 닫아도 tmux 서버와 세션이 살아있다 | **Must (핵심)** |
| FR-302 | WezTerm 재실행 후 `tmux attach -t <name>`으로 이전 세션에 복귀한다 | **Must (핵심)** |
| FR-303 | 자동 attach 기능을 제공하되 **반드시 탈출 경로를 함께 제공**한다 | Should |

**FR-303 근거**: "WezTerm 켜면 자동 attach"는 편리하지만, tmux나 설정이 깨졌을 때 **터미널 자체에 진입 불가한 벽돌 상태**를 만든다. 별도 `launch_menu` 항목 또는 환경변수(`WEZMUX_NO_AUTOATTACH=1`) 스킵 경로가 없으면 이 기능은 구현하지 않는다.

### 5.4 문서 (FR-4xx)

| ID | 요구사항 | 우선순위 |
|---|---|---|
| FR-401 | README 최상단에 경로 상호운용 안내를 둔다 (`cd C:\...` 대신 `/c/...`, `cygpath`) | Must |
| FR-402 | 백신 오탐 가능성과 대응을 명시한다 | Must |
| FR-403 | winget 부재/차단 환경의 수동 설치 경로를 문서화한다 | Must |
| FR-404 | 네이티브 Windows 콘솔 앱 사용 시 `winpty` 사용법을 안내한다 | Should |
| FR-405 | 왜 pmux 등 대안이 아니라 진짜 tmux인지 설명한다 (프로젝트 정체성) | Should |

---

## 6. 성공 기준

모두 **검증 가능한 시나리오**로 기술한다.

| ID | 시나리오 | 판정 |
|---|---|---|
| AC-1 | 깨끗한 Windows 11 VM에서 `setup.cmd` 1회 실행 → 재실행 없이 WezTerm에서 tmux 프롬프트 도달 | Pass/Fail |
| AC-2 | `tmux new -s work` → `Ctrl+B, D` → **WezTerm 프로세스 완전 종료** → WezTerm 재실행 → `tmux attach -t work` → 이전 작업 상태 복귀 | **Pass/Fail (핵심)** |
| AC-3 | `setup.cmd` 2회 연속 실행 시 설정 중복·파괴 없음 | Pass/Fail |
| AC-4 | 기존 `.wezterm.lua` / `.tmux.conf` 보유 상태에서 실행 → 원본이 백업되고 기존 설정이 계속 동작 | Pass/Fail |
| AC-5 | pane 안에서 `git status`, `ssh`, `grep -r`, `ls`, `cd` 정상 동작 | Pass/Fail |
| AC-6 | winget이 없는 환경에서 실행 → 명확한 오류 메시지와 수동 설치 안내 출력 (조용한 실패 금지) | Pass/Fail |

---

## 7. 리스크 레지스터

| ID | 심각도 | 리스크 | 완화책 |
|---|---|---|---|
| R-1 | 심각 | **세션 지속성 미검증.** tmux 서버는 데몬화되므로 원칙적으로 생존하나, WezTerm의 자식 프로세스 트리 정리 방식 및 MSYS2 프로세스의 pty 파괴 후 생존 여부는 조합에 따라 다르다. 실패 시 프로젝트 존재 이유 소멸 | **코드 작성 전 수동 재현 필수** (8절 SPIKE-1) |
| R-2 | 높음 | **네이티브 Windows 콘솔 앱 호환.** MSYS2 pty는 named pipe 에뮬레이션이라 `python.exe` 등이 TTY 미감지 → 블록 버퍼링, REPL 먹통. 최신 ConPTY 지원으로 완화되었으나 tmux 내부에서는 예외 보고 있음 | MSYS2 python 기본 사용 + `winpty` 설치 + `.bashrc` alias. README 명시 |
| R-3 | 높음 | **winget 부재/차단.** Windows 10 구버전, Store 차단 사내 PC | 사전 감지 후 수동 설치 경로 안내 (FR-403, AC-6) |
| R-4 | 높음 | **UAC/관리자 권한.** MSYS2는 `C:\msys64` 설치로 승격 요구 가능 → 권한 없는 사용자 이탈 | 사전 고지(FR-109). 사용자 지정 설치 경로 옵션 검토 |
| R-5 | 높음 | **백신/EDR 오탐.** `msys-2.0.dll`의 fork() 에뮬레이션은 CrowdStrike·Cylance류에서 오탐 이력 존재. **완화만 가능, 해결 불가** | README 명시 (FR-402). 예외 등록 안내 |
| R-6 | 중간 | **`.wezterm.lua` 파괴.** WezTerm 사용자는 공들인 설정 보유 확률 높음. 덮어쓰면 신뢰 상실 | 모듈 require 방식 + 백업 (FR-202/203) |
| R-7 | 중간 | **자동 attach 자충수.** 깨지면 터미널 진입 불가 | 탈출 경로 필수화 (FR-303) |
| R-8 | 중간 | **경로 상호운용 마찰.** `cd C:\Users\...`가 bash에서 실패. 기능 결함은 아니나 첫 5분 이탈 요인 | README 최상단 안내 (FR-401) |
| R-9 | 중간 | **사내 프록시.** pacman이 프록시 뒤에서 실패 | 오류 메시지에 프록시 설정법 링크 |
| R-10 | 낮음 | **CI 검증 한계.** GH Actions `windows-latest`에 winget 미탑재, WezTerm은 GUI라 헤드리스 불가 | `msys2/setup-msys2` 액션으로 tmux 계층만 자동 테스트 + 전체 플로우는 수동 체크리스트 |
| R-11 | 낮음 | **MSYS2 ssh + ConPTY Ctrl+C 충돌.** MSYS2 `/usr/bin/ssh`에서 Ctrl+C 시 로컬 ssh가 죽는 사례 보고 (출처: pmux README) | 네이티브 `C:\Windows\System32\OpenSSH\ssh.exe` 우선 사용 안내 검토 |

---

## 8. 선행 검증 (Spike)

**구현 착수 전 반드시 수행.** 여기서 결과가 갈리면 프로젝트 방향 자체가 바뀐다.

### SPIKE-1 — 세션 지속성 (최우선, 블로킹)

> **실행 절차서**: [`spikes/spike-1-session-persistence.md`](../spikes/spike-1-session-persistence.md)
> 아래는 개요이며, 실제 실행은 절차서를 따른다.

```
1. MSYS2 + tmux 수동 설치
2. WezTerm에서 MSYS2 bash 실행
3. tmux new -s spike
4. 장시간 실행 프로세스 시작 (예: while true; do date; sleep 1; done)
5. Ctrl+B, D 로 detach
6. WezTerm 창 완전 종료 (프로세스 종료 확인)
7. WezTerm 재실행 → tmux ls → tmux attach -t spike
8. 4번 프로세스가 계속 돌고 있었는지 확인
```

**판정**: 실패 시 → WezTerm의 프로세스 종료 정책 조사 → 필요 시 tmux 서버를 별도 detached 프로세스로 선기동하는 우회 설계 검토. 이마저 실패하면 D-3(세션 지속 범위) 재협상.

### SPIKE-2 — 네이티브 콘솔 앱

tmux pane 안에서 네이티브 `python.exe` 인터랙티브 REPL 실행. 프롬프트·에코·Ctrl+C 정상 동작 확인. 실패 시 `winpty python.exe` 재시도. → 11.1절 결정에 입력.

### SPIKE-3 — WezTerm 키 통과

WezTerm이 `Ctrl+B`를 가로채지 않고 tmux 리더로 전달하는지 확인. `Ctrl+Shift+*` 계열과의 충돌 목록 작성.

---

## 9. 유사 프로젝트 분석 — pmux

**대상**: https://github.com/pirogom/pmux (MIT, 조사일 2026-08-29)

### 정체

tmux 포팅·래퍼가 아닌 **완전한 재구현**. Go + Wails v2 + xterm.js 기반 **독립 GUI 애플리케이션**이며 Windows ConPTY를 직접 사용한다. **pmux 자체가 터미널 에뮬레이터**이므로 WezTerm 안에서 도는 것이 아니라 WezTerm을 대체한다.

### 결정사항 대비 평가

| 결정 | pmux | 판정 |
|---|---|---|
| D-1 진짜 tmux | tmux 아님. `tmux new -s`·`attach -t`·`Ctrl+B D` 없음. GUI 버튼 조작 | 미충족 |
| D-3 창 닫아도 유지 | **충족.** 코드 확인: GUI가 데몬을 `CREATE_NO_WINDOW` + `DETACHED_PROCESS`로 분리 spawn (`pkg/server/exec_windows.go:16`), `app.go:43`에서 `EnsureServerRunning` | 충족 |
| D-5 WezTerm 고정 | 정면 충돌. pmux 사용 시 WezTerm 미사용 | 미충족 |
| D-4 plug and play | 릴리스에 prebuilt exe 존재(v0.1.11). 소스 빌드는 Go 1.20+/Wails/Node 16+ 필요 | 부분 충족 |
| D-7 공개 OSS | MIT | 충족 |

### 결정적 미충족

`.tmux.conf` 호환 없음 / tmux 근육기억 사용 불가 / **SSH 원격 접속 시 로컬-원격 조작 통일 불가**.

### 성숙도

첫 커밋 2026-08-14, 최신 2026-08-28 → **약 2주**. 커밋 38개, **기여자 1명**, v0.1.11. 최근 커밋이 "ANSI 깨짐 방지", "WebSocket 바이너리 전환", "ConPTY 리사이즈 직렬화" 등 터미널 기본기 버그 수정에 집중 — 안정화 진행 중.

### 결론

**대체재가 아님.** 같은 불편함에서 출발했으나 정반대 방향(재구현 + GUI 우선)으로 간 프로젝트로, 서로 다른 사용자층을 겨냥한다. wezmux는 "리눅스와 동일한 tmux"를 원하는 층, pmux는 "Windows다운 GUI 멀티플렉서"를 원하는 층.

### 건질 것 (중요)

pmux README가 wezmux의 리스크를 독립적으로 검증해 준다.

1. **R-11 근거**: MSYS2 `/usr/bin/ssh`는 POSIX PTY 에뮬레이션과 ConPTY 간 시그널 충돌로 `Ctrl+C` 시 로컬 ssh 프로세스가 죽는다. → 네이티브 Windows OpenSSH 권장.
2. **conhost 우회 기법**: 시스템 `conhost.exe`가 MSYS2 `-defterm` 셸의 ConPTY 연결을 끊는 버그가 있어, pmux는 Windows Terminal의 `OpenConsole.exe` + `conpty.dll`(MIT)을 바이너리에 임베드해 우회했다. wezmux가 같은 증상을 만나면 참고할 해법.

---

## 10. 저장소 구조 (제안)

```
wezmux/
├── setup.cmd                  # 진입점 (얇은 런처)
├── scripts/
│   ├── setup.ps1              # 본체 로직
│   ├── uninstall.ps1          # FR-111
│   └── lib/                   # 감지·설치·백업 모듈
├── config/
│   ├── wezmux.lua             # WezTerm 설정 모듈 (require 대상)
│   └── tmux.conf              # tmux 기본 설정
├── requirements/
│   └── wezmux-requirements.md # 본 문서
├── spikes/
│   └── spike-1-session-persistence.md  # SPIKE-1 검증 절차/결과
├── docs/
│   ├── troubleshooting.md     # 백신·프록시·권한·경로
│   └── manual-install.md      # winget 없는 환경
├── .github/workflows/
│   └── test.yml               # msys2/setup-msys2 기반 tmux 계층 테스트
├── README.md
└── LICENSE                    # MIT
```

---

## 11. 열린 이슈 / 가정

### 11.1 `python`의 정체 (미확정 가정)

D-8의 `python`이 **MSYS2 python**인지 **Windows 네이티브 `python.exe`**인지 미확정.

- **현재 가정**: MSYS2 python(`pacman -S python`)을 기본으로 설치하고, 네이티브 `python.exe` 호출은 `winpty` 래퍼로 보조.
- **가정이 틀릴 경우**: R-2의 심각도가 높음 → 심각으로 상승하며, 기존 Windows Python 환경(venv, pip 패키지, IDE 연동)과의 정합성 문제가 새로 발생한다.
- **해소 방법**: SPIKE-2 수행 후 확정.

### 11.2 기타

| ID | 이슈 |
|---|---|
| OI-1 | MSYS2 설치 경로를 `C:\msys64` 고정으로 갈 것인가, 사용자 지정 허용할 것인가 (R-4 연관) |
| OI-2 | `MSYSTEM` 환경변수를 `MSYS`로 둘 것인가 `UCRT64`로 둘 것인가 |
| OI-3 | 자동 attach를 기본 활성으로 할 것인가 옵트인으로 할 것인가 (FR-303) |
| OI-4 | 기존 `.tmux.conf` 보유자에게 병합을 시도할 것인가, 건드리지 않을 것인가 (FR-205) |

---

## 12. 판정 요약

**실현 가능성: 가능. 신뢰도 높음.**

"Windows는 tmux를 설치할 수 없다"는 전제가 사실이 아니었으므로, 이 프로젝트는 새로운 기술을 발명하는 일이 아니라 **이미 동작하는 조합을 자동화하는 일**이다. MSYS2 tmux는 업스트림 소스 그대로이므로 핵심 요구(G-2)는 구현 비용 없이 충족된다.

**따라서 성패는 구현 난이도가 아니라 낯선 환경에서의 실패 처리 품질에 달려 있다.** winget 없음(R-3), 권한 없음(R-4), 백신 차단(R-5), 기존 설정 존재(R-6) — 이 네 가지에 대한 우아한 폴백이 곧 제품의 가치다.

**다음 행동: SPIKE-1을 수행한다.** 통과하면 나머지는 배관 작업이고, 실패하면 D-3을 재협상한다.

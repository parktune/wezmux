# SPIKE-1 — 세션 지속성 검증 절차

| 항목 | 값 |
|---|---|
| Spike ID | SPIKE-1 |
| 대상 요구사항 | FR-301, FR-302 / 성공기준 AC-2 |
| 대상 리스크 | R-1 (심각) |
| 상태 | ⬜ 미실행 |
| 소요 예상 | 약 15분 (설치 시간 제외) |
| 실행일 | |
| 실행자 | |

---

## 1. 이 검증이 블로킹인 이유

wezmux의 존재 이유는 "창을 닫아도 작업이 살아있다"는 것 하나다. 이게 안 되면 남는 건 "Windows에 tmux 설치해 주는 스크립트"뿐이고, 그건 프로젝트를 만들 만한 가치가 없다.

tmux 서버는 데몬화되므로 **원칙적으로는** 클라이언트가 죽어도 살아남는다. 그러나 실제로는 세 계층이 각자 다른 규칙으로 프로세스를 죽인다.

1. **WezTerm** — 창을 닫을 때 자식 프로세스 트리를 어디까지 정리하는가
2. **Windows Job Object** — 부모에 묶인 프로세스를 강제 종료하는가
3. **MSYS2 런타임** — pty가 파괴된 뒤 프로세스가 고아 상태로 생존하는가

세 계층 모두 통과해야 성립하며, 이건 문서를 읽어서 알 수 있는 게 아니라 **실측해야 하는 값**이다.

### 왜 `tmux ls`만으로는 불충분한가

이 검증에서 가장 흔한 오판은 재부착 후 `tmux ls`에 세션이 보이는 걸 보고 성공으로 처리하는 것이다.

**세션 레코드가 살아있는 것과 그 안의 프로세스가 계속 돌았던 것은 다른 문제다.** pane 안의 프로세스만 SIGHUP으로 죽고 껍데기 세션만 남는 경우가 실제로 존재하며, 이 경우 사용자 관점에서는 "빌드 돌려놓고 창 닫았는데 돌아와 보니 빌드가 멈춰 있음" — 완전한 실패다.

그래서 이 절차는 **1초마다 타임스탬프를 기록하는 프로세스**를 심어두고, 창이 닫혀 있던 구간에 **로그 공백이 있는지**로 판정한다. 이게 이 문서의 핵심 설계다.

---

## 2. 판정 기준

| 판정 | 조건 |
|---|---|
| ✅ **PASS** | 재부착 성공 **AND** 로그에 3초 초과 공백 없음 |
| ⚠️ **PARTIAL** | 재부착은 성공했으나 로그에 공백 존재 (세션은 살고 프로세스는 죽음) |
| ❌ **FAIL** | `tmux ls`에 세션 없음 또는 tmux 서버 프로세스 소멸 |

PARTIAL도 **요구사항 미충족**이다. 통과 기준은 PASS 하나뿐이다.

---

## 3. 사전 준비

> 이미 설치되어 있다면 3.3으로 건너뛴다.

### 3.1 WezTerm / MSYS2 설치 (PowerShell)

```powershell
winget install --id wez.wezterm -e
winget install --id MSYS2.MSYS2 -e
```

### 3.2 tmux 설치 (MSYS2 셸)

`C:\msys64\msys2_shell.cmd` 실행 후:

```bash
pacman -Syu          # 런타임 갱신 시 창이 닫힐 수 있음 → 재실행 후 아래 계속
pacman -Su
pacman -S --needed tmux
```

### 3.3 환경 기록

검증 결과는 환경과 함께 기록해야 재현 가능하다. 아래를 실행해 9절 표에 채운다.

**PowerShell:**
```powershell
[System.Environment]::OSVersion.Version
wezterm --version
```

**MSYS2 bash:**
```bash
uname -a
tmux -V
```

> `wezterm`이 PATH에 없으면 전체 경로를 쓴다: `C:\Program Files\WezTerm\wezterm.exe`

---

## 4. 검증 절차

### STEP 0 — 깨끗한 상태 확보

기존 프로세스가 결과를 오염시키지 않도록 정리한다.

**PowerShell:**
```powershell
Get-Process wezterm-gui, wezterm, tmux -ErrorAction SilentlyContinue | Stop-Process -Force
Get-Process wezterm-gui, wezterm, tmux -ErrorAction SilentlyContinue   # 아무것도 안 나와야 함
```

**MSYS2 bash (남은 로그 제거):**
```bash
rm -f ~/spike1.log
```

---

### STEP 1 — WezTerm에서 MSYS2 bash 직접 기동

**중요**: 사용자 설정을 건드리지 않으면서도 실제 설계(FR-201: `default_prog` = MSYS2 bash)와 동일한 프로세스 트리를 만들기 위해, WezTerm이 bash를 **직접** 띄우게 한다. 다른 셸 안에서 bash를 중첩 실행하면 프로세스 트리 깊이가 달라져 결과가 왜곡된다.

**PowerShell:**
```powershell
wezterm start -- C:\msys64\usr\bin\bash.exe -l
```

**기대 결과**: 새 WezTerm 창이 뜨고 MSYS2 bash 프롬프트가 보인다.

☐ 통과 / ☐ 실패 — 메모:

---

### STEP 2 — tmux 세션 생성 및 서버 PID 기록

WezTerm 안의 bash에서:

```bash
tmux new -s spike
```

세션 진입 후, 서버 PID를 기록한다.

```bash
tmux display-message -p 'tmux server pid = #{pid}'
```

> ⚠️ **함정**: 여기서 나오는 PID는 **MSYS2 PID**이며 Windows PID와 다르다. PowerShell의 `Get-Process`와 직접 비교하면 안 된다. Windows PID가 필요하면 MSYS2에서 `ps -W | grep tmux`를 쓴다.

**기록:** MSYS2 PID = ________  /  Windows PID (`ps -W | grep tmux`) = ________

---

### STEP 3 — 마커 프로세스 기동 (판정의 근거)

tmux 세션 **안에서** 1초마다 epoch + 사람이 읽을 수 있는 시각을 함께 기록한다.

```bash
while true; do date '+%s %F %T'; sleep 1; done | tee -a ~/spike1.log
```

**기대 결과**: 화면에 1초 간격으로 시각이 출력되고, 동시에 `~/spike1.log`에 쌓인다.

**최소 10초 이상 흐르는 것을 눈으로 확인한 뒤** 다음 단계로 간다.

☐ 통과 / ☐ 실패 — 메모:

---

### STEP 4 — detach

```
Ctrl+B  →  D
```

**기대 결과**: 화면 하단에 `[detached (from session spike)]`가 출력되고 일반 bash 프롬프트로 복귀한다.

☐ 통과 / ☐ 실패 — 메모:

> `Ctrl+B`가 먹지 않으면 SPIKE-3(WezTerm 키 통과) 문제다. SPIKE-1과는 별개 이슈이므로 여기 기록하고, 임시로 `tmux detach`를 타이핑해 진행한다.

---

### STEP 5 — WezTerm 창 완전 종료

> ⚠️ **반드시 창의 X 버튼으로 닫는다.** bash에 `exit`를 입력하는 것과 X 버튼 클릭은 프로세스 종료 경로가 완전히 다르다. 실사용 시나리오는 X 버튼이므로 그쪽을 검증해야 한다. 종료 확인 대화상자가 뜨면 종료를 선택한다.

**닫은 시각을 기록한다** (초 단위까지): ________

---

### STEP 6 — 사멸/생존 확인 (결정적 관측)

창을 닫은 직후 **PowerShell**에서:

```powershell
# 6-A. WezTerm이 진짜 죽었는가 → 아무것도 안 나와야 정상
Get-Process wezterm-gui, wezterm -ErrorAction SilentlyContinue

# 6-B. tmux 서버가 살아있는가 → 프로세스가 나와야 정상
Get-Process tmux -ErrorAction SilentlyContinue
```

| 관측 | 기대 | 실제 |
|---|---|---|
| 6-A WezTerm 프로세스 | 없음 | |
| 6-B tmux 서버 프로세스 | 존재 | |

> 6-A에 프로세스가 남아 있으면 창이 완전히 닫히지 않은 것이다. 검증이 무효이므로 STEP 0부터 다시 한다.
>
> 6-B가 비어 있으면 이 시점에서 **FAIL 확정**이다. 7절 F-A로 간다.

**최소 30초 대기한 뒤** 다음 단계로 간다. (공백이 있다면 충분히 벌어지도록)

---

### STEP 7 — 재부착

**PowerShell:**
```powershell
wezterm start -- C:\msys64\usr\bin\bash.exe -l
```

**새 WezTerm 창의 bash에서:**
```bash
tmux ls
```

**기대 결과**: `spike: 1 windows (created ...)` 형태로 세션이 보인다.

```bash
tmux attach -t spike
```

**기대 결과**: 시각이 계속 출력되고 있는 화면으로 복귀한다.

| 관측 | 기대 | 실제 |
|---|---|---|
| `tmux ls`에 spike 존재 | 존재 | |
| attach 성공 | 성공 | |
| 화면에 시각이 **계속 갱신** 중 | 갱신됨 | |

> 화면이 멈춰 있다면 프로세스가 죽은 것이다. 8절 F-C로 간다.

---

### STEP 8 — 로그 공백 검사 (최종 판정)

attach된 상태에서 `Ctrl+B → D`로 다시 detach한 뒤(또는 새 pane에서) 실행한다.

```bash
# 8-A. 3초를 초과하는 공백이 있는가 → 출력이 없어야 PASS
awk 'p && $1-p>3 { print "GAP: " ($1-p) "s   " prev "  ->  " $2" "$3 } { p=$1; prev=$2" "$3 }' ~/spike1.log

# 8-B. 총 기록 줄 수 (참고용)
wc -l ~/spike1.log

# 8-C. 창을 닫았던 시각 전후 육안 확인
grep -n "$(date -d '5 minutes ago' '+%F %H:')" ~/spike1.log | head -5
```

**8-A가 아무것도 출력하지 않으면 → 프로세스가 한 번도 끊기지 않았다는 뜻이다. PASS.**

| 관측 | 결과 |
|---|---|
| 8-A 공백 검출 결과 | ☐ 공백 없음(PASS) / ☐ 공백 있음 → 길이: ____ 초 |
| 8-B 총 줄 수 | |

---

### STEP 9 — 정리

```bash
tmux kill-session -t spike
rm -f ~/spike1.log
```

---

## 5. 보조 검증 (STEP 8이 PASS인 경우에만)

기본 시나리오가 통과했다면, 실사용에 가까운 조건 두 가지를 추가로 확인한다. 실패해도 SPIKE-1 판정을 뒤집지는 않으나 후속 이슈로 기록한다.

| ID | 시나리오 | 결과 |
|---|---|---|
| S1-b | 세션 2개(`spike-a`, `spike-b`)를 동시에 띄우고 STEP 4~7 반복 → 둘 다 생존하는가 | ☐ |
| S1-c | detach 상태로 **10분 이상** 방치 후 재부착 → 생존하는가 (타임아웃/스윕 로직 유무 확인) | ☐ |
| S1-d | 재부착 시 스크롤백 히스토리와 작업 디렉터리가 보존되는가 | ☐ |

---

## 6. 결과 판정

| | |
|---|---|
| **최종 판정** | ☐ PASS  ☐ PARTIAL  ☐ FAIL |
| **근거** (STEP 6-B / 7 / 8-A) | |
| **다음 행동** | |

- **PASS** → R-1 종결. 스캐폴딩 착수. 남은 건 배관 작업이다.
- **PARTIAL / FAIL** → 7절 진단 트리로 이동. 우회 설계 검토 후 재실행하거나 D-3 재협상.

---

## 7. 실패 진단 트리

### F-A — tmux 서버 프로세스 자체가 없음 (STEP 6-B 실패)

**해석**: WezTerm 또는 Windows가 자식 프로세스 트리를 통째로 몰살했다. Job Object에 묶여 있을 가능성이 높다.

**확인**:
```powershell
# WezTerm이 Job Object를 쓰는지 간접 확인 — 창 닫기 전에 실행해 부모-자식 관계 확인
Get-CimInstance Win32_Process -Filter "Name='tmux.exe'" | Select ProcessId, ParentProcessId, CommandLine
```

**우회 후보**:
1. **tmux 서버 선기동** — wezmux 런처가 WezTerm **밖에서** `tmux start-server`를 먼저 띄우고, WezTerm 안에서는 클라이언트만 attach한다. 서버가 WezTerm의 자식이 아니게 되어 트리 몰살을 회피한다. **가장 유망한 우회안.**
2. `setsid tmux start-server`로 세션 리더 분리
3. WezTerm의 종료 정책 관련 설정 조사 (`skip_close_confirmation_for_processes_named` 등 프로세스 취급 관련 옵션)

### F-B — tmux 서버는 살아있으나 세션이 없음

**해석**: 서버가 재시작되었거나, 재부착 시 다른 소켓을 보고 있다.

**확인**:
```bash
ls -la /tmp/tmux-*/          # 소켓 경로
echo $TMPDIR
tmux -S /tmp/tmux-$(id -u)/default ls
```

**우회 후보**: `.tmux.conf` 또는 wezmux 런처에서 소켓 경로를 명시적으로 고정 (`tmux -S <고정경로>`). MSYS2의 `TMPDIR`이 세션마다 달라지는지 확인.

### F-C — attach는 되는데 로그에 공백 (PARTIAL)

**해석**: 세션 레코드는 남았으나 pane 내부 프로세스가 SIGHUP으로 죽었다. **가장 까다로운 실패 유형**이다.

**확인**:
```bash
tmux show-options -g | grep -i remain
tmux list-panes -a -F '#{pane_id} #{pane_dead} #{pane_pid}'
```

**우회 후보**: pane 프로세스가 tmux 서버가 아닌 pty에 묶여 있는 경우다. F-A의 서버 선기동안이 여기도 함께 해결할 가능성이 높으므로 우선 시도한다.

### F-D — attach는 되나 화면이 깨지거나 멈춤

**해석**: 기능 실패가 아니라 렌더링/크기 재협상 문제다. **SPIKE-1 판정을 FAIL로 내리지 않는다.**

**조치**: `Ctrl+B → :refresh-client -S` 또는 `tmux attach -d`로 회복되는지 확인하고, 별도 이슈로 기록한다. pmux가 같은 계열 문제("ConPTY 리사이즈 직렬화", "ANSI 깨짐 방지")를 반복 수정한 이력이 있으므로 참고 대상이다.

---

## 8. 관측 로그 (자유 기술)

> 예상과 달랐던 점, 재현되지 않은 현상, 중간에 바꾼 조건 등을 남긴다. 나중에 F-x 분기를 다시 탈 때 이 메모가 가장 비싼 정보가 된다.

```
(작성)
```

---

## 9. 환경 기록

| 항목 | 값 |
|---|---|
| Windows 버전/빌드 | |
| WezTerm 버전 | |
| MSYS2 런타임 (`uname -a`) | |
| tmux 버전 | |
| 백신/EDR 제품 | |
| 관리자 권한 여부 | |
| MSYS2 설치 경로 | |

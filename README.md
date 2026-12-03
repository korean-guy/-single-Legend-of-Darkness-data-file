# 최신 릴리즈
* [최신 릴리즈 바로가기](https://github.com/korean-guy/Legend-of-Darkness-data/releases/tag/latest)
* [릴리즈 목록 바로가기](https://github.com/korean-guy/Legend-of-Darkness-data/releases)
# RPG Maker 2003 공동 편집 자동화 가이드

RPG Maker 2003의 핵심 데이터 파일(`.ldb`, `.lmt`, `.lmu`)과 게임 데이터 파일(`game data/`)을 GitHub에서 안전하게 공동 편집하고, 변경 내역을 자동으로 XML 분할·병합 및 `Releases`에 반영하기 위한 저장소입니다.

---

## 1. 관리 범위와 에셋 분리 정책

* **GitHub 자동화 대상:**
  * 데이터베이스(`RPG_RT.ldb`), 맵 트리(`RPG_RT.lmt`), 맵 파일(`MapXXXX.lmu`) 및 이를 분할·재조립한 XML/릴리스 데이터
  * `game data/` 폴더에 관리하는 `.ldb`, `.lmt`, `.lmu` 외 각종 게임 데이터 파일(이미지, 음악, 효과음, 설정파일, JSON 등 및 `.zip` 압축파일)
* **직접 공유 대상:** 용량이 크고 계속 늘어나는 기타 대용량 리소스는 GitHub 저장소 외부 경로로 직접 공유

---

## 2. 저장소 구조

* `.gitattributes` : 저장소 루트에 위치하며 `*.edb linguist-language=XML` 등 Git 속성/언어 판별 규칙을 정의합니다.
* `upload/` : 업로드된 데이터 및 게임 데이터 파일을 격리해 처리·정리하는 작업 폴더(`upload/game data/` 포함)
* `game data/` : 업로드 및 압축 해제가 완료된 게임 데이터 파일 보관 폴더
* `source code/db_parts/` : `RPG_RT.ldb`를 섹션별 폴더 및 50개 단위 구간 폴더(`0001_0050/` 등) 안의 항목별 개별 XML(`태그명_XXXX.xml`), `_container.xml`, `manifest.txt`로 분할 저장한 폴더
* `source code/lmt_parts/` : `RPG_RT.lmt`를 분할 저장한 XML 폴더 및 `manifest.txt`
* `source code/map_parts/` : 각 맵(`.lmu`)을 맵별 하위 폴더 및 이벤트 단위로 분할 저장한 XML 폴더 및 `manifest.txt`
* `.github/workflows/convert.yml` : 변환, 분할, 재조립, 브랜치/PR 생성, 오토 라벨 부여, 릴리스 이관·갱신, Discord 알림을 담당하는 워크플로우
* `.github/workflows/pr-conflict-notify.yml` : PR 생성·갱신 또는 `main` 병합 시 병합 충돌(Conflict) 발생 여부를 감지해 Discord 알림을 발송하는 워크플로우

---

## 3. 작업 및 업로드 방법

1. **파일 업로드:**
   * `.ldb`, `.lmt`, `.lmu` 및 `game data/`용 게임 데이터 파일을 개별 또는 여러 개 업로드하거나, **`.zip` 압축파일**로 올려도 자동으로 압축 해제 후 격리·처리됩니다.
   * GitHub 웹 업로드는 개별 파일 **25MB** 제한 및 한 번의 커밋 총량 제한이 있으므로, 대용량 파일은 **20~24MB 이하**로 분할 압축하거나 필요한 단위로 나누어 커밋하세요.
   * 데이터 처리시간 2~5분 소요
   * 업로드 시 **Commit changes**의 **제목**을 적으면 브랜치명(`제목-update-...`)과 PR 제목에 반영되며, **내용(본문)**에 작업 메모를 적으면 PR 설명에 함께 기록됩니다.
2. **자동 브랜치 및 PR 생성:**
   * 업로드된 파일 종류와 입력한 제목에 따라 브랜치 이름과 PR 제목이 한국 시간(`Asia/Seoul`, KST) 기준으로 자동 생성되며, 해당 라벨(`Database`, `MapTree`, `MAP`, `GAME DATA`)도 자동으로 부여됩니다.
     * `.ldb` 포함 → `DB`
     * `.lmt` 포함 → `MapTree`
     * `.lmu` 포함 → `MAP`
     * `game data/`용 파일 포함 → `GAMEDATA`
     * 예시: `아이템수정-update-DB-20261130-130600` (제목 미입력 시 `update-DB-20261130-130600`)
3. **진행 중인 PR에 추가 수정 반영하기:**
   * 아직 병합되지 않은 PR의 작업 내용을 이어서 수정해야 할 때는 `main`이 아닌 **해당 PR의 브랜치(`...-update-...`)를 선택한 뒤** 수정된 파일(`.ldb`, `.lmt`, `.lmu` 등)을 다시 업로드하세요.
   * 새 PR이 중복 생성되지 않고 **기존 PR의 변경 내역이 최신 상태로 자동 갱신**됩니다.
4. **PR 검토 및 병합 기준:**
   * **`.ldb`, `.lmt`, `.lmu` 업로드 및 반영 PR:** 실수 방지를 위해 **수동 검토 후 `Merge pull request`**로 진행합니다.
   * **`game data/` 파일만 변경된 PR:** 기본적으로 수동 검토 후 병합하며, `game data/` 내 `.zip` 직접 업로드 등 상황에 따라 PR 생성 스킵 플래그가 적용될 수 있습니다.
5. **릴리스 이관, 최신 릴리스(`latest`) 갱신 및 다운로드:**
   * `main` 병합 시 한국 시간(`Asia/Seoul`, KST) 기준 `YYMMDD_HHMMSS`(예: `261202_203049`) 타임스탬프를 사용해 최신 릴리스 제목을 **`Latest Update(타임스탬프)`**(태그 `latest`)로 갱신합니다(릴리스 생성 시간 **4~7분** 소요).
   * 기존 `latest` 릴리스가 있으면 이전 자산을 **`Update(타임스탬프)`**(태그 `update-타임스탬프`) 릴리스로 이관해 누적 보관하며, 용량이 큰 `Legend.of.Darkness.zip`은 이전 릴리스에서 제외합니다.
   * **`game data/` 변동이 있는 경우:**
     * `game data/` 내 추가·수정·이름변경(`AMR`) 파일이 있을 때 **`update.file.zip`**이 생성됩니다(삭제 파일 목록은 포함하지 않음).
     * `game data/` 변동(`A`, `M`, `R`, `D`) 내역을 `[추가]`, `[수정]`, `[이름변경]`, `[삭제]`로 기록한 **`game data log.txt`**가 생성되어 릴리스에 포함됩니다.
     * 현재 `game data/` 리소스와 최신 DB/맵 데이터를 묶어 **`Legend.of.Darkness.zip`**을 재생성합니다.
   * **`game data/` 변동이 없는 경우:**
     * 기존 `latest`의 `Legend.of.Darkness.zip`을 그대로 유지하며, `update.file.zip`과 `game data log.txt`는 생성하지 않습니다.
   * **최종 릴리스 파일 목록:**
     * **최신 릴리스 (`Latest Update(타임스탬프)`, 태그 `latest`)**
       * `Legend.of.Darkness.zip`
       * `maps.zip`
       * `RPG_RT.ldb`
       * `RPG_RT.lmt`
       * `update.file.zip` (`game data/` 추가·수정·이름변경 시 생성)
       * `game data log.txt` (`game data/` 변동 시 생성)
     * **이전 릴리스 (`Update(타임스탬프)`, 태그 `update-타임스탬프`)**
       * `maps.zip`
       * `RPG_RT.ldb`
       * `RPG_RT.lmt`
       * `update.file.zip` (해당 시점 생성분)
       * `game data log.txt` (해당 시점 생성분)
       * ※ `Legend.of.Darkness.zip`은 제외
6. **알림 및 실패 처리:**
   * 작업 실패 시 `upload/` 및 임시 작업 폴더를 정리합니다.
   * `DISCORD_WEBHOOK_URL` 설정 시 PR 생성/갱신, `main` 릴리스 갱신, 그리고 PR 병합 충돌 감지 시 `[Github]` 접두사로 Discord 알림이 발송됩니다.

---

## 4. 충돌(Conflict) 발생 시 해결 규칙

1. 다른 작업이 먼저 `main`에 병합되어 같은 항목/이벤트가 겹치면 PR에 충돌이 표시되며, Discord로 `[Github] PR 충돌(Conflict)이 감지되었습니다.` 알림이 발송됩니다.
2. 충돌이 발생한 해당 PR을 엽니다.
3. `Releases`의 `latest`에서 최신 `RPG_RT.ldb`, `RPG_RT.lmt`, `maps.zip`, `Legend.of.Darkness.zip` 또는 변경분 `update.file.zip`을 내려받습니다.
4. 본인 작업 내용을 최신 데이터 기준으로 다시 반영한 뒤 새로 업로드해 새 PR로 진행합니다.
5. 기존 충돌 PR은 내용을 확인한 뒤 **Close pull request**로 정리합니다.

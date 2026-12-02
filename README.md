# RPG Maker 2003 공동 편집 자동화 가이드

RPG Maker 2003(CP949)의 핵심 데이터 파일(`.ldb`, `.lmt`, `.lmu`)과 게임 데이터 파일(`game data/`)을 GitHub에서 안전하게 공동 편집하고, 변경 내역을 자동으로 XML 분할·병합 및 `Releases`에 반영하기 위한 저장소입니다[span_1](start_span)[span_1](end_span).

---

## 1. 관리 범위와 에셋 분리 정책

* **GitHub 자동화 대상:**
  * 데이터베이스(`RPG_RT.ldb`), 맵 트리(`RPG_RT.lmt`), 맵 파일(`MapXXXX.lmu`) 및 이를 분할·재조립한 XML/릴리스 데이터[span_2](start_span)[span_2](end_span)
  * `game data/` 폴더에 관리하는 `.ldb`, `.lmt`, `.lmu` 외 각종 게임 데이터 파일(이미지, 음악, 효과음, 설정파일, JSON 등 및 `.zip` 압축파일)[span_3](start_span)[span_3](end_span)
* **직접 공유 대상:** 용량이 크고 계속 늘어나는 기타 대용량 리소스는 GitHub 저장소 외부 경로로 직접 공유

---

## 2. 저장소 구조

* `.gitattributes` : 저장소 루트에 위치하며 `*.edb linguist-language=XML` 등 Git 속성/언어 판별 규칙을 정의합니다.
* `upload/` : 업로드된 데이터 및 게임 데이터 파일을 격리해 처리·정리하는 작업 폴더(`upload/game data/` 포함)[span_4](start_span)[span_4](end_span)
* `game data/` : 업로드 및 압축 해제가 완료된 게임 데이터 파일 보관 폴더[span_5](start_span)[span_5](end_span)
* `source code/db_parts/` : `RPG_RT.ldb`를 섹션별 폴더 및 50개 단위 구간 폴더(`0001_0050/` 등) 안의 항목별 개별 XML(`태그명_XXXX.xml`), `_container.xml`, `manifest.txt`로 분할 저장한 폴더[span_6](start_span)[span_6](end_span)
* `source code/lmt_parts/` : `RPG_RT.lmt`를 분할 저장한 XML 폴더 및 `manifest.txt`[span_7](start_span)[span_7](end_span)
* `source code/map_parts/` : 각 맵(`.lmu`)을 맵별 하위 폴더 및 이벤트 단위로 분할 저장한 XML 폴더 및 `manifest.txt`[span_8](start_span)[span_8](end_span)
* `.github/workflows/convert.yml` : 변환, 분할, 재조립, 브랜치/PR 생성, 릴리스 이관·갱신, Discord 알림을 담당하는 워크플로우[span_9](start_span)[span_9](end_span)

---

## 3. 작업 및 업로드 방법

1. **파일 업로드:**
   * `.ldb`, `.lmt`, `.lmu` 및 `game data/`용 게임 데이터 파일을 개별 또는 여러 개 업로드하거나, **`.zip` 압축파일**로 올려도 자동으로 압축 해제 후 격리·처리됩니다[span_10](start_span)[span_10](end_span).
   * GitHub 웹 업로드는 개별 파일 **25MB** 제한 및 한 번의 커밋 총량 제한이 있으므로, 대용량 파일은 **20~24MB 이하**로 분할 압축하거나 필요한 단위로 나누어 커밋하세요.
   * 데이터 처리시간 2~5분 소요
   * 업로드 시 커밋 메시지 본문에 작업 메모를 적으면 PR 설명에 함께 기록됩니다[span_11](start_span)[span_11](end_span).
2. **자동 브랜치 및 PR 생성:**
   * 업로드된 파일 종류에 따라 브랜치 이름과 PR 제목이 한국 시간(`Asia/Seoul`, KST) 기준으로 자동 생성됩니다[span_12](start_span)[span_12](end_span).
     * `.ldb` 포함 → `DB`[span_13](start_span)[span_13](end_span)
     * `.lmt` 포함 → `MapTree`[span_14](start_span)[span_14](end_span)
     * `.lmu` 포함 → `MAP`[span_15](start_span)[span_15](end_span)
     * `game data/`용 파일 포함 → `GAMEDATA`[span_16](start_span)[span_16](end_span)
     * 예시: `update-MAP-GAMEDATA-20261130-130600`[span_17](start_span)[span_17](end_span)
3. **PR 검토 및 병합 기준:**
   * **`.ldb`, `.lmt`, `.lmu` 업로드 및 반영 PR:** 실수 방지를 위해 **수동 검토 후 `Merge pull request`**로 진행합니다.
   * **`game data/` 파일만 변경된 PR:** 기본적으로 수동 검토 후 병합하며, `game data/` 내 `.zip` 직접 업로드 등 상황에 따라 PR 생성 스킵 플래그가 적용될 수 있습니다[span_18](start_span)[span_18](end_span).
4. **릴리스 이관, 최신 릴리스(`latest`) 갱신 및 다운로드:**
   * `main` 병합 시 한국 시간(`Asia/Seoul`, KST) 기준 `YYMMDD_HHMMSS`(예: `261202_203049`) 타임스탬프를 사용해 최신 릴리스 제목을 **`Latest Update(타임스탬프)`**(태그 `latest`)로 갱신합니다(릴리스 생성 시간 **4~7분** 소요)[span_19](start_span)[span_19](end_span).
   * 기존 `latest` 릴리스가 있으면 이전 자산을 **`Update(타임스탬프)`**(태그 `update-타임스탬프`) 릴리스로 이관해 누적 보관하며, 용량이 큰 `Legend.of.Darkness.zip`은 이전 릴리스에서 제외합니다[span_20](start_span)[span_20](end_span).
   * **`game data/` 변동이 있는 경우:**
     * `game data/` 내 추가·수정·이름변경(`AMR`) 파일이 있을 때 **`update.file.zip`**이 생성됩니다(삭제 파일 목록은 포함하지 않음)[span_21](start_span)[span_21](end_span).
     * `game data/` 변동(`A`, `M`, `R`, `D`) 내역을 `[추가]`, `[수정]`, `[이름변경]`, `[삭제]`로 기록한 **`game data log.txt`**가 생성되어 릴리스에 포함됩니다[span_22](start_span)[span_22](end_span).
     * 현재 `game data/` 리소스와 최신 DB/맵 데이터를 묶어 **`Legend.of.Darkness.zip`**을 재생성합니다[span_23](start_span)[span_23](end_span).
   * **`game data/` 변동이 없는 경우:**
     * 기존 `latest`의 `Legend.of.Darkness.zip`을 그대로 유지하며, `update.file.zip`과 `game data log.txt`는 생성하지 않습니다[span_24](start_span)[span_24](end_span).
   * **최종 릴리스 파일 목록:**
     * **최신 릴리스 (`Latest Update(타임스탬프)`, 태그 `latest`)**[span_25](start_span)[span_25](end_span)
       * `Legend.of.Darkness.zip`[span_26](start_span)[span_26](end_span)
       * `maps.zip`[span_27](start_span)[span_27](end_span)
       * `RPG_RT.ldb`[span_28](start_span)[span_28](end_span)
       * `RPG_RT.lmt`[span_29](start_span)[span_29](end_span)
       * `update.file.zip` (`game data/` 추가·수정·이름변경 시 생성)[span_30](start_span)[span_30](end_span)
       * `game data log.txt` (`game data/` 변동 시 생성)[span_31](start_span)[span_31](end_span)
     * **이전 릴리스 (`Update(타임스탬프)`, 태그 `update-타임스탬프`)**[span_32](start_span)[span_32](end_span)
       * `maps.zip`[span_33](start_span)[span_33](end_span)
       * `RPG_RT.ldb`[span_34](start_span)[span_34](end_span)
       * `RPG_RT.lmt`[span_35](start_span)[span_35](end_span)
       * `update.file.zip` (해당 시점 생성분)[span_36](start_span)[span_36](end_span)
       * `game data log.txt` (해당 시점 생성분)[span_37](start_span)[span_37](end_span)
       * ※ `Legend.of.Darkness.zip`은 제외[span_38](start_span)[span_38](end_span)
5. **알림 및 실패 처리:**
   * 작업 실패 시 `upload/` 및 임시 작업 폴더를 정리합니다[span_39](start_span)[span_39](end_span).
   * `DISCORD_WEBHOOK_URL` 설정 시 PR 생성/갱신 및 `main` 릴리스 갱신 알림이 `[Github]` 접두사로 발송됩니다[span_40](start_span)[span_40](end_span).

---

## 4. 충돌(Conflict) 발생 시 해결 규칙

1. 충돌이 발생한 해당 PR을 엽니다.
2. `Releases`의 `latest`에서 최신 `RPG_RT.ldb`, `RPG_RT.lmt`, `maps.zip`, `Legend.of.Darkness.zip` 또는 변경분 `update.file.zip`을 내려받습니다.
3. 본인 작업 내용을 최신 데이터 기준으로 다시 반영한 뒤 새로 업로드해 새 PR로 진행합니다.
4. 기존 충돌 PR은 내용을 확인한 뒤 **Close pull request**로 정리합니다.

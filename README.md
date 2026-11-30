# RPG Maker 2003 공동 편집 자동화 가이드

RPG Maker 2003(CP949)의 핵심 데이터 파일(`.ldb`, `.lmt`, `.lmu`)과 게임 데이터 파일(`game data/`)을 GitHub에서 안전하게 공동 편집하고, 변경 내역을 자동으로 XML 분할·병합 및 `Releases`에 반영하기 위한 저장소입니다.

---

## 1. 관리 범위와 에셋 분리 정책

* **GitHub 자동화 대상:**
  * 데이터베이스(`RPG_RT.ldb`), 맵 트리(`RPG_RT.lmt`), 맵 파일(`MapXXXX.lmu`) 및 이를 분할·재조립한 XML/릴리스 데이터
  * `game data/` 폴더에 관리하는 `.ldb`, `.lmt`, `.lmu` 외 각종 게임 데이터 파일(이미지, 오디오 등 및 `.zip` 압축 내 파일)
* **직접 공유 대상:** 용량이 크고 계속 늘어나는 기타 대용량 리소스는 GitHub 저장소 외부 경로로 직접 공유

---

## 2. 저장소 구조

* `upload/` : 업로드된 데이터 및 게임 데이터 파일을 격리해 처리·정리하는 작업 폴더(`upload/game data/` 포함)
* `game data/` : 업로드 및 병합이 완료된 게임 데이터 파일 보관 폴더
* `source code/db_parts/` : `RPG_RT.ldb`를 분할 저장한 XML 폴더(항목 목록은 50개 단위로 분할)
* `source code/lmt_parts/` : `RPG_RT.lmt`를 분할 저장한 XML 폴더
* `source code/map_parts/` : 각 맵(`.lmu`)을 맵별 하위 폴더 및 이벤트 단위로 분할 저장한 XML 폴더
* `.github/workflows/convert.yml` : 변환, 분할, 게임 데이터 정리, 브랜치/PR 생성, `latest` 릴리스 배포, Discord 알림을 담당하는 워크플로우

---

## 3. 작업 및 업로드 방법

1. **파일 업로드:**
   * `.ldb`, `.lmt`, `.lmu` 및 `game data/`용 게임 데이터 파일을 개별 또는 여러 개 업로드하거나, **`.zip` 압축파일**로 올려도 자동으로 압축 해제 후 격리·처리됩니다.
   * 데이터 처리시간 2~5분 소요
   * 업로드 시 커밋 메시지 본문에 작업 메모를 적으면 PR 설명의 `[편집자 메모]`에 함께 기록됩니다.
2. **자동 브랜치 및 PR 생성:**
   * 업로드된 파일 종류에 따라 브랜치 이름과 PR 제목이 한국 시간(`Asia/Seoul`, KST) 기준으로 자동 생성됩니다.
     * `.ldb` 포함 → `DB`
     * `.lmt` 포함 → `MapTree`
     * `.lmu` 포함 → `MAP`
     * `game data/`용 파일 포함 → `GAMEDATA`
     * 예시: `update-MAP-GAMEDATA-20261130-130600`
3. **수동 PR 검토 및 병합:**
   * 실수나 잘못된 파일 반영을 막기 위해 `main` 브랜치 병합은 **수동 검토 후 `Merge pull request`**로 진행합니다.
4. **최신 릴리스(`latest`) 갱신 및 다운로드:**
   * `main` 병합이 완료되면 `Releases`의 `latest` 릴리스가 자동으로 갱신됩니다.(릴리스 생성 시간 4~8분 소요)
   * `RPG_RT.ldb`, `RPG_RT.lmt` 및 재조립된 **원본 `.lmu` 파일**이 릴리스에 포함됩니다.
   * `game data/` 폴더를 압축한 **`Legend of Darkness.zip`** 파일이 함께 올라가며, 이 압축파일 안에도 `RPG_RT.ldb`, `RPG_RT.lmt` 및 **원본 `.lmu` 파일**이 포함됩니다.
5. **실패 및 충돌 알림:**
   * 작업 실패 시 `upload/` 및 임시 작업 폴더를 정리하고 Discord로 실패 알림을 보냅니다.
   * `main` 병합 후 기존 열린 PR에 충돌(`CONFLICTING`)이 생기면 Discord로 충돌 안내가 발송됩니다.

---

## 4. 충돌(Conflict) 발생 시 해결 규칙

1. Discord 충돌 알림에 표시된 해당 PR을 엽니다.
2. `Releases`의 `latest`에서 최신 `RPG_RT.ldb`, `RPG_RT.lmt`, 원본 `.lmu` 파일 또는 `Legend of Darkness.zip`을 내려받습니다.
3. 본인 작업 내용을 최신 데이터 기준으로 다시 반영한 뒤 새로 업로드해 새 PR로 진행합니다.
4. 기존 충돌 PR은 내용을 확인한 뒤 **Close pull request**로 정리합니다.

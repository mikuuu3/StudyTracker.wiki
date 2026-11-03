# ERD 설계 (SQL 스크립트)
- 사용 DB: SQLite 3.9 이상 (표현식 인덱스 사용 기준)

## 1. 전체 구조 개요

| 테이블 | 설명 | 관계 |
|---|---|---|
| subject | 과목 정보 | study_record(1:N), goal(1:N) |
| study_record | 공부 기록 (타이머 종료 시 1건 저장) | subject(N:1) |
| goal | 목표 시간 (일일/주간, 전체/과목별) | subject(N:1, 선택) |
| setting | 앱 설정 (배경) | 관계 없음 (단일 행) |

---

## 2. subject 테이블

요구사항: 과목별 타이머, 과목별 비율 통계 반영

```sql
CREATE TABLE subject (
    id          INTEGER PRIMARY KEY AUTOINCREMENT,
    name        TEXT NOT NULL COLLATE NOCASE,
    color       TEXT NOT NULL DEFAULT '#22B14C',
    is_archived INTEGER NOT NULL DEFAULT 0,
    created_at  TEXT NOT NULL DEFAULT (datetime('now', 'localtime')),

    CONSTRAINT uq_subject_name UNIQUE (name),
    CONSTRAINT ck_subject_name_len CHECK (length(name) BETWEEN 1 AND 50),
    CONSTRAINT ck_subject_archived CHECK (is_archived IN (0, 1))
);
```

- `name` : UNIQUE 적용 → 동일한 과목명 중복 생성 방지. COLLATE NOCASE로 영문 대소문자만 다른 이름도 중복 처리
  - NOCASE는 영문(A-Z)만 대소문자를 무시하며, 한글은 대소문자가 없어 영향 없음
  - `WHERE name = @name` 조회에도 같은 비교 규칙이 자동 적용됨
- `color` : 과목별 비율, 주간 그래프에서 과목 구분에 사용하는 색상 코드
- `is_archived` : 과목 삭제 대신 숨김 처리 (0 = 사용, 1 = 숨김). 과목을 숨겨도 과거 기록과 통계 유지
- `created_at` : 로컬 시간 기준 YYYY-MM-DD HH:MM:SS 문자열로 저장
- 과목 물리 삭제는 하지 않음 (`study_record` FK 보호)
- **보완 사항 (애플리케이션 로직)**: 아카이브 과목과 동일 이름으로 신규 생성 시 `uq_subject_name` 충돌 발생 → "숨겨진 동일 이름의 과목이 있습니다. 복구하시겠습니까?" 흐름으로 처리하거나 생성 전 중복 체크

---

## 3. study_record 테이블

요구사항: 기록 저장, 오늘 총합, 과목별 비율, 주간 그래프 반영

```sql
CREATE TABLE study_record (
    id           INTEGER PRIMARY KEY AUTOINCREMENT,
    subject_id   INTEGER NOT NULL,
    study_date   TEXT NOT NULL,
    started_at   TEXT NOT NULL,
    ended_at     TEXT NOT NULL,
    duration_sec INTEGER NOT NULL,

    CONSTRAINT fk_study_record_subject FOREIGN KEY (subject_id)
        REFERENCES subject(id) ON DELETE RESTRICT,
    CONSTRAINT ck_study_record_duration CHECK (duration_sec >= 0),
    CONSTRAINT ck_study_record_time CHECK (started_at <= ended_at)
);

CREATE INDEX idx_study_record_date ON study_record (study_date);
CREATE INDEX idx_study_record_subject_date ON study_record (subject_id, study_date);
```

- `subject_id` : 과목 삭제 시도를 방지하고 참조 무결성을 보장하기 위해 `ON DELETE RESTRICT` 설정
- `study_date` : 날짜별 집계용 컬럼. YYYY-MM-DD 문자열로 저장하며, 시작 시각(`started_at`)의 날짜 기준 (자정을 넘겨도 시작일에 귀속)
- `started_at`, `ended_at` : 로컬 시간 기준 YYYY-MM-DD HH:MM:SS 문자열로 저장. 같은 형식이라 문자열 비교로 시간 순서 확인 가능
- `duration_sec` : 일시정지를 제외한 실제 공부 시간(초). `ended_at - started_at`과 다를 수 있어 별도 저장
- `ck_study_record_time` : 종료 시간이 시작 시간보다 빠른 데이터 입력을 차단하는 제약조건
- 통계(오늘 총합, 과목별 비율, 주간 그래프)는 별도 테이블 없이 이 테이블을 집계해서 계산
- 인덱스는 날짜 범위 조회(오늘, 주간, 달력)와 과목별 집계를 기준으로 설정

---

## 4. goal 테이블

요구사항: 목표 시간 설정 및 달성률 표시 반영

```sql
CREATE TABLE goal (
    id          INTEGER PRIMARY KEY AUTOINCREMENT,
    subject_id  INTEGER NULL,
    type        TEXT NOT NULL,
    target_sec  INTEGER NOT NULL,

    CONSTRAINT fk_goal_subject FOREIGN KEY (subject_id)
        REFERENCES subject(id) ON DELETE RESTRICT,
    CONSTRAINT ck_goal_type CHECK (type IN ('DAILY', 'WEEKLY')),
    CONSTRAINT ck_goal_target CHECK (target_sec > 0)
);

CREATE UNIQUE INDEX uq_goal_scope ON goal (IFNULL(subject_id, 0), type);
```

- `subject_id` : NULL이면 전체 목표, 값이 있으면 해당 과목의 목표. 과목은 물리 삭제하지 않으므로 `ON DELETE RESTRICT` 적용
- `type` : `CHECK (type IN ('DAILY', 'WEEKLY'))`로 대문자 'DAILY', 'WEEKLY' 값만 허용
- `target_sec` : 목표 시간(초)
- 달성률은 저장하지 않음. `study_record` 합계 / `target_sec`으로 조회 시 계산
- **동일 조건 목표 중복 방지**
  - `uq_goal_scope` : `IFNULL(subject_id, 0)`과 `type`에 거는 UNIQUE 표현식 인덱스
  - 전체 목표(`subject_id IS NULL`)를 0으로 변환해 NULL 중복 허용 문제를 우회 → 전체 목표와 과목별 목표의 중복을 DB에서 차단
  - 별도 컬럼이 없어 INSERT 시 추가로 지정할 값 없음
- 과목 아카이브 시 해당 과목의 goal은 조회에서 제외 (데이터는 유지)

---

## 5. setting 테이블

요구사항: 배경 설정 기능 반영

```sql
CREATE TABLE setting (
    id               INTEGER PRIMARY KEY DEFAULT 1,
    background_type  TEXT NOT NULL DEFAULT 'COLOR',
    background_value TEXT NOT NULL DEFAULT '#FFFFFF',

    CONSTRAINT ck_setting_single_row CHECK (id = 1),
    CONSTRAINT ck_setting_bg_type CHECK (background_type IN ('COLOR', 'IMAGE'))
);

INSERT OR IGNORE INTO setting (id) VALUES (1);
```

- `id` : `CHECK (id = 1)` 적용 → 단일 행만 유지 (싱글톤 테이블)
  - id를 생략하고 INSERT하면 SQLite가 id를 자동 채번(2)해 `ck_setting_single_row`에 막혀 오류 발생
  - 값 변경은 항상 `UPDATE setting ... WHERE id = 1`로만 처리
- `background_type` : CHECK 제약조건으로 'COLOR', 'IMAGE' 허용값만 저장 가능
- `background_value` : COLOR면 색상 코드(HEX), IMAGE면 이미지 경로
- 다른 테이블과 FK 관계 없음. 초기 행은 스키마 생성 시 INSERT (`OR IGNORE`로 재실행해도 중복 오류 없음)

---

## 6. 관계 요약 (ERD 텍스트 표현)

```
subject (1) ──< (N) study_record     [과목 삭제 시 RESTRICT]
subject (0..1) ──< (N) goal          [goal.subject_id NULL이면 전체 목표, 과목 삭제 시 RESTRICT]
setting                              (독립 테이블, 단일 행)
```

- `subject.id` → `study_record.subject_id` (기록은 반드시 하나의 과목에 속함)
- `subject.id` → `goal.subject_id` (선택, NULL 허용)

---

## 7. 요구사항 반영 정리

| 요구사항 | 구현 방식 |
|---|---|
| 과목별 타이머 | subject 선택 후 종료 시 study_record 1건 저장 |
| 기록 저장 | study_record |
| 오늘 총합 | `study_date = 오늘`의 `duration_sec` 합계 |
| 과목별 비율 | `subject_id`별 합계 / 전체 합계 |
| 주간 그래프 | 이번 주(일~토) `study_date`별 합계 |
| 목표 시간, 달성률 | goal.target_sec 대비 study_record 합계 (주간 목표는 이번 주 일~토 기준) |
| 배경 설정 | setting |

---

## 8. 추가 옵션 확장 시 변경점

| 기능 | 변경 사항 |
|---|---|
| 달력에 공부한 날 표시 | 변경 없음 (`study_date` 집계) |
| Pomodoro 모드 | study_record에 `mode` 컬럼 추가, setting에 집중/휴식 시간 컬럼 추가 |
| 그룹 랭킹 | users, study_group, group_member 테이블 추가 및 서버 DB 필요 |

---

## 9. SQLite 적용 시 주의사항

- **외래키 활성화**: SQLite는 연결마다 `PRAGMA foreign_keys = ON;`을 실행해야 FK와 ON DELETE RESTRICT가 동작함. 꺼져 있으면 FK 제약이 무시되므로 DB 연결 생성 코드에서 반드시 설정
- **날짜/시간 형식**: 별도 날짜 타입이 없으므로 TEXT로 저장
  - 날짜: YYYY-MM-DD
  - 일시: YYYY-MM-DD HH:MM:SS (로컬 시간)
  - 앱에서 저장할 때도 같은 형식으로 변환해야 비교, 정렬, 집계가 정상 동작
- **트랜잭션**: 문장 하나(INSERT 1건 등)는 자동으로 트랜잭션 처리됨. 여러 문장을 묶는 작업(예: 목표 UPDATE 후 INSERT)은 명시적 트랜잭션으로 실행
- **저널 모드 WAL (선택)**: `PRAGMA journal_mode = WAL;`을 설정하면 읽기와 쓰기를 동시에 처리하는 성능이 향상됨
  - 한 번 설정하면 DB 파일에 유지되므로 EnsureCreated에서 1회만 실행
  - 단일 프로세스 데스크톱 앱에서는 체감 효과가 작음
  - DB 파일 옆에 `-wal`, `-shm` 파일이 함께 생겨, DB 파일을 복사하거나 백업할 때 같이 다뤄야 함
  - 필수 범위에서는 기본 모드로 두고, 쓰기 지연이 체감될 때 적용
- **불리언**: 별도 타입이 없으므로 INTEGER 0/1 사용
- **문자열 길이**: VARCHAR(n)의 길이는 강제되지 않으므로 필요한 컬럼은 CHECK (length(...))로 제한
- **주간 집계**: YEARWEEK() 함수가 없으므로 date(), strftime()으로 이번 주 일요일과 토요일을 계산하거나, 앱에서 기간(시작일, 종료일)을 파라미터로 전달
- **DB 파일**: .db 파일 하나로 저장됨. 팀 공유 시 DB 파일은 Git에 올리지 않고 DDL 스크립트로 생성
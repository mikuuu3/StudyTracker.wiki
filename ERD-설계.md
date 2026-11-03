# ERD 설계 (SQL 스크립트)
- 사용 DB: MySQL 8.0.16 이상 (CHECK 제약조건 적용 기준)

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
    id          BIGINT AUTO_INCREMENT PRIMARY KEY,
    name        VARCHAR(50) NOT NULL,
    color       VARCHAR(7) NOT NULL DEFAULT '#22B14C',
    is_archived BOOLEAN NOT NULL DEFAULT FALSE,
    created_at  DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT uq_subject_name UNIQUE (name)
);
```

- `name` : UNIQUE 적용 → 동일한 과목명 중복 생성 방지
- `color` : 과목별 비율, 주간 그래프에서 과목 구분에 사용하는 색상 코드
- `is_archived` : 과목 삭제 대신 숨김 처리. 과목을 숨겨도 과거 기록과 통계 유지
- 과목 물리 삭제는 하지 않음 (`study_record` FK 보호)
- **보완 사항 (애플리케이션 로직)**: 아카이브 과목과 동일 이름으로 신규 생성 시 `uq_subject_name` 충돌 발생 → "숨겨진 동일 이름의 과목이 있습니다. 복구하시겠습니까?" 흐름으로 처리하거나 생성 전 중복 체크

---

## 3. study_record 테이블

요구사항: 기록 저장, 오늘 총합, 과목별 비율, 주간 그래프 반영

```sql
CREATE TABLE study_record (
    id           BIGINT AUTO_INCREMENT PRIMARY KEY,
    subject_id   BIGINT NOT NULL,
    study_date   DATE NOT NULL,
    started_at   DATETIME NOT NULL,
    ended_at     DATETIME NOT NULL,
    duration_sec INT NOT NULL,

    CONSTRAINT fk_study_record_subject FOREIGN KEY (subject_id) 
        REFERENCES subject(id) ON DELETE RESTRICT,
    CONSTRAINT ck_study_record_duration CHECK (duration_sec >= 0),
    CONSTRAINT ck_study_record_time CHECK (started_at <= ended_at),
    
    INDEX idx_study_record_date (study_date),
    INDEX idx_study_record_subject_date (subject_id, study_date)
);
```

- `subject_id` : 과목 삭제 시도를 방지하고 참조 무결성을 보장하기 위해 `ON DELETE RESTRICT` 설정
- `study_date` : 날짜별 집계용 컬럼. 시작 시각(`started_at`)의 날짜 기준으로 저장 (자정을 넘겨도 시작일에 귀속)
- `duration_sec` : 일시정지를 제외한 실제 공부 시간(초). `ended_at - started_at`과 다를 수 있어 별도 저장
- `ck_study_record_time` : 종료 시간이 시작 시간보다 빠른 데이터 입력을 차단하는 제약조건 추가
- 통계(오늘 총합, 과목별 비율, 주간 그래프)는 별도 테이블 없이 이 테이블을 집계해서 계산
- 인덱스는 날짜 범위 조회(오늘, 주간, 달력)와 과목별 집계를 기준으로 설정

---

## 4. goal 테이블

요구사항: 목표 시간 설정 및 달성률 표시 반영

```sql
CREATE TABLE goal (
    id          BIGINT AUTO_INCREMENT PRIMARY KEY,
    subject_id  BIGINT NULL,
    type        VARCHAR(10) NOT NULL,
    target_sec  INT NOT NULL,
    subject_key BIGINT GENERATED ALWAYS AS (IFNULL(subject_id, 0)) STORED,
 
    CONSTRAINT fk_goal_subject FOREIGN KEY (subject_id)
        REFERENCES subject(id) ON DELETE RESTRICT,
    CONSTRAINT ck_goal_type CHECK (type IN ('DAILY', 'WEEKLY')),
    CONSTRAINT ck_goal_target CHECK (target_sec > 0),
    CONSTRAINT uq_goal_scope UNIQUE (subject_key, type)
);
```

- `subject_id` : NULL이면 전체 목표, 값이 있으면 해당 과목의 목표. 과목은 물리 삭제하지 않으므로 `ON DELETE RESTRICT` 적용
- `type` : `CHECK (type IN ('DAILY', 'WEEKLY'))`를 추가하여 대문자 'DAILY', 'WEEKLY' 값만 허용하도록 도메인 무결성 강화
- `target_sec` : 목표 시간(초)
- 달성률은 저장하지 않음. `study_record` 합계 / `target_sec`으로 조회 시 계산
- **동일 조건 목표 중복 방지**
  - `subject_key` : `IFNULL(subject_id, 0)`으로 계산되는 생성 컬럼. 전체 목표(`subject_id IS NULL`)를 0으로 변환해 NULL 중복 허용 문제를 우회
  - `uq_goal_scope` : `(subject_key, type)` UNIQUE → 전체 목표와 과목별 목표의 중복을 DB에서 차단
  - `INSERT` 시 `subject_key`는 지정하지 않음 (자동 계산)
- 과목 아카이브 시 해당 과목의 `goal`은 조회에서 제외 (데이터는 유지)

---

## 5. setting 테이블

요구사항: 배경 설정 기능 반영

```sql
CREATE TABLE setting (
    id               INT PRIMARY KEY DEFAULT 1,
    background_type  VARCHAR(10) NOT NULL DEFAULT 'COLOR',
    background_value VARCHAR(255) NOT NULL DEFAULT '#FFFFFF',

    CONSTRAINT ck_setting_single_row CHECK (id = 1),
    CONSTRAINT ck_setting_bg_type CHECK (background_type IN ('COLOR', 'IMAGE'))
);

INSERT INTO setting (id) VALUES (1);
```

- `id` : `CHECK (id = 1)` 적용 → 단일 행만 유지 (싱글톤 테이블)
- `background_type` : `CHECK` 제약조건을 통해 'COLOR', 'IMAGE' 허용값만 저장 가능하도록 보완
- `background_value` : `COLOR`면 색상 코드(HEX), `IMAGE`면 이미지 경로
- 다른 테이블과 FK 관계 없음. 초기 행은 스키마 생성 시 1회 INSERT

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
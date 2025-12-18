# PL/SQL 기반 사용자 관리 공통 모듈

본 프로젝트는 **PL/SQL을 활용한 사용자 관리 공통 모듈**로,  
회원 가입·수정·탈퇴부터 통계 조회, 로그 및 이력 관리까지  
**데이터 무결성과 운영 안정성**을 중심으로 설계·구현했습니다.

---

## 📌 프로젝트 개요

- **목적**
  - 회원 관리 핵심 기능을 PL/SQL 기반 공통 모듈로 구현
  - 이력 추적, 감사 로그, 권한 제어를 고려한 DB 설계
  - ERP 및 업무 시스템 환경에서 활용 가능한 구조 검증

- **특징**
  - DB 레벨 비즈니스 로직 처리 (Procedure / Function)
  - 변경 이력 및 로그에 Autonomous Transaction 적용
  - 사용자 권한 기반 데이터 접근 및 수정 제어
  - Cursor 기반 조회 및 통계 처리

---

## 📁 주요 파일 설명

- `hgw_cust_mng_pkg.sql`
  - 사용자 관리 PL/SQL 패키지 코드입니다.
  - 회원 가입·수정·탈퇴, 조회, 통계 등 핵심 로직을 포함합니다.

- `hgw_PLSQL_사용자모듈화.pdf`
  - 프로젝트 설계와 구현 배경을 설명한 문서입니다.
  - 데이터 모델 개요, 주요 절차 및 트랜잭션 처리 전략 등이 정리되어 있습니다.

---

## 🗂 데이터 모델 (ERD)

- **users**
  - 회원 기본 정보 저장
  - `is_admin` 필드를 통한 내부 사용자 구분

- **users_history**
  - 회원 정보 수정·탈퇴 이력 저장
  - 변경 컬럼, 작업 유형, 변경 시점 기록

- **green_log**
  - 회원 관리 작업 로그 저장
  - 로그 레벨 및 카테고리 기반 관리

---

## ⚙️ 주요 기능

### 1. 회원 가입 (INSERT_CUST)
- 입력값 유효성 검증
  - 비밀번호 규칙, 만 14세 이상 여부
  - 이메일/전화번호 중복 체크
- 비밀번호 해시 처리
- 가입 성공/실패 로그 기록

### 2. 회원 정보 변경 (UPDATE_CUST)
- 수정 요청 컬럼만 동적 UPDATE
- 사용자 권한별 수정 범위 제한
- 변경 이력 `users_history` 테이블에 컬럼 단위 저장
- Cursor 기반 처리 및 예외 핸들링

### 3. 회원 탈퇴 (DELETE_CUST)
- 사용자 데이터 삭제
- Trigger를 통한 이력 자동 기록
- Autonomous Transaction 적용으로 이력 독립 보존
- 로그 기록 처리

### 4. 회원 정보 조회 (GET_USER_INFO)
- 사용자 상세 정보 조회
- Cursor 기반 조회
- 가입 경과 개월 수 계산

### 5. 회원 통계 조회 (GET_USER_STATISTICS)
- 전체 회원 수 / 활성 회원 수
- 내부 사용자 수
- 최근 30일 신규 가입자 수
- 성별 통계 제공

### 6. 로그 처리 모듈 (WRITE_LOG)
- 회원 관리 전반 로그 기록
- 로그 레벨: DEBUG / INFO / WARN / ERROR
- Autonomous Transaction 적용

---

## 🧪 테스트

- 회원 가입 / 수정 / 탈퇴 정상 동작 확인
- 권한별 수정 제한 검증
- 이력 및 로그 자동 기록 확인
- 예외 상황 처리 테스트 완료

---

## 🛠 기술 스택

- **DBMS**: Oracle Database
- **Language**: PL/SQL
- **Tech**
  - Stored Procedure / Function
  - Trigger
  - Cursor
  - Autonomous Transaction

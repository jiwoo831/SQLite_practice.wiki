# 1. sqlite3.exe 실행 화면
<img width="914" height="573" alt="스크린샷 2025-12-01 185350" src="https://github.com/user-attachments/assets/1e19b799-c3dc-47e2-b34f-a3ac8c6a27e6" />

* sqlite3.exe를 실행하여 SQLite 쉘 환경에 진입한 초기 화면입니다. 정상적으로 버전 정보가 출력되고 프롬프트가 활성화되었습니다.

# 2. CREATE TABLE 실행 및 .table 확인 화면
<img width="873" height="643" alt="스크린샷 2025-12-01 185937" src="https://github.com/user-attachments/assets/3a789694-8846-494f-86f7-cfdd40afe468" />

* CREATE TABLE 명령어로 department 테이블을 정의하고, .tables 명령어를 통해 테이블이 정상적으로 생성되었는지 확인했습니다.

# 3. INSERT 실행 및 SELECT 조회 결과 화면 (오류 포함)
<img width="1178" height="743" alt="스크린샷 2025-12-01 193639" src="https://github.com/user-attachments/assets/14742b9d-c9c5-4a7d-b449-f6d4a3002cf0" />

* 데이터를 삽입(INSERT)하는 과정에서 기본키 중복 오류(UNIQUE constraint failed)를 확인하였으며, 이후 정상 데이터를 입력하고 SELECT 문으로 전체 목록을 조회했습니다.

# 4. .save 및 .open 실행 화면
<img width="972" height="785" alt="스크린샷 2025-12-01 194054" src="https://github.com/user-attachments/assets/a0788d91-189c-4a9c-be91-7f7246e5b1e2" />

* .save 명령어로 데이터베이스를 univ 파일로 저장하고, .open 명령어로 다시 불러와 테이블과 데이터가 유지되는 것을 확인했습니다.

# 5. 실습 소감# 1. sqlite3.exe 실행 화면
<img width="914" height="573" alt="스크린샷 2025-12-01 185350" src="https://github.com/user-attachments/assets/1e19b799-c3dc-47e2-b34f-a3ac8c6a27e6" />

* sqlite3.exe를 실행하여 SQLite 쉘 환경에 진입한 초기 화면입니다. 정상적으로 버전 정보가 출력되고 프롬프트가 활성화되었습니다.

# 2. CREATE TABLE 실행 및 .table 확인 화면
<img width="873" height="643" alt="스크린샷 2025-12-01 185937" src="https://github.com/user-attachments/assets/3a789694-8846-494f-86f7-cfdd40afe468" />

* CREATE TABLE 명령어로 department 테이블을 정의하고, .tables 명령어를 통해 테이블이 정상적으로 생성되었는지 확인했습니다.

# 3. INSERT 실행 및 SELECT 조회 결과 화면 (오류 포함)
<img width="1178" height="743" alt="스크린샷 2025-12-01 193639" src="https://github.com/user-attachments/assets/14742b9d-c9c5-4a7d-b449-f6d4a3002cf0" />

* 데이터를 삽입(INSERT)하는 과정에서 기본키 중복 오류(UNIQUE constraint failed)를 확인하였으며, 이후 정상 데이터를 입력하고 SELECT 문으로 전체 목록을 조회했습니다.

# 4. .save 및 .open 실행 화면
<img width="972" height="785" alt="스크린샷 2025-12-01 194054" src="https://github.com/user-attachments/assets/a0788d91-189c-4a9c-be91-7f7246e5b1e2" />

* .save 명령어로 데이터베이스를 univ 파일로 저장하고, .open 명령어로 다시 불러와 테이블과 데이터가 유지되는 것을 확인했습니다.

# 5. 실습 소감
이번 실습에서는 SQLite의 명령줄 인터페이스 환경에서 직접 SQL 쿼리를 작성하며 데이터베이스를 구축해 보았습니다. `CREATE `문으로 데이터의 구조인 스키마를 먼저 정의하고 그 규칙에 맞춰 `INSERT`와 `SELECT`로 데이터를 조작하는 과정을 통해 데이터베이스의 논리적 흐름을 익혔습니다. 특히 중복된 ID 입력 시 발생한 오류를 직접 확인하며  기본키의 중요성을 깨달았으며 `.save` 명령어를 통해 메모리상의 데이터가 실제 파일로 저장되는 데이터베이스의 영속성 원리를 이해할 수 있었습니다.

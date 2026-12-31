# Wonjun Woo

**Computer Sciences Student @ University of Wisconsin–Madison**  
**Cybersecurity & Information Security Enthusiast**  
**B.S. in Computer Sciences · Expected December 2027 · GPA: 3.66 / 4.00**

[English](#-english) · [한국어](#-한국어)

---

## 🇺🇸 English

### About Me

I am a Computer Sciences student at UW–Madison, pursuing a B.S. in Computer Sciences expected in December 2027. **My primary interests are cybersecurity and information security**, particularly application security, identity and access management (IAM), mobile security, privacy and data protection, and systems-level memory safety. I am interested in understanding how software can be designed, tested, and operated to protect users, systems, and data—not only how features are implemented.

I explore these areas with Kotlin/Android, Flutter/Dart, and C/Linux. My projects have involved account and data deletion, authorization rules, audit logging, secure-storage testing, and memory-safety analysis. I also work with the UW–Madison Library Technology Group, supporting Windows and macOS endpoints and assisting with account, identity, and access workflows in a real user environment. This combination of software development and hands-on IT support is shaping my interest in practical, software-focused security.

- **Education:** University of Wisconsin–Madison, B.S. in Computer Sciences (Expected December 2027)
- **Cumulative GPA:** 3.66 / 4.00
- **Primary Interests:** Cybersecurity · Information Security · Application Security · Identity & Access Management · Privacy & Data Protection · Systems Security
- **Email:** [wwoo3@wisc.edu](mailto:wwoo3@wisc.edu)

### Technical Skills

| Area | Technologies |
|---|---|
| Programming Languages | C, C++, Java, Python, JavaScript, Kotlin, Dart, SQL, R, Bash |
| Mobile & UI | Flutter, Jetpack Compose, Android SDK, JavaFX |
| Data & Backend | Firebase, Cloud Firestore, Room Database, MySQL |
| Systems & Low-Level Development | Linux, x86-64 Assembly, FUSE, QEMU, Valgrind |
| Security & Privacy Topics (Project Experience) | Authentication and authorization, owner-scoped access control, account/data lifecycle, audit logging, secure-storage testing, memory-safety analysis |
| Development & Operations Tools | Git, Docker, PowerShell, Active Directory |
| Web | HTML, CSS |
| Professional Development | CompTIA Security+ (in progress) · Cisco CCNA (in progress) |

### Selected Projects & Security-Relevant Work

#### 1. The Creator’s Cottage — Flutter Community Application

**Role:** Volunteer Full-Stack Mobile Developer  
**Period:** Sep. 2025–Oct. 2025; Mar. 2026–Present  
**Technologies:** Flutter, Dart, MySQL

Contributed to account lifecycle, content management, and privacy features for a community application, with particular attention to how user data and privileged actions are handled.

- Implemented account deletion, reporting, blocking, gallery moderation, and privacy features
- Designed an idempotent, retryable media-deletion workflow for user-generated content to make repeated requests and failure recovery safer
- Considered path confinement and dead-letter handling for failed deletion and retry scenarios
- Worked on capability-based access control, admin step-up authentication, audit logging, and secure-storage testing

**Security relevance:** User-data lifecycle management, authorization boundaries, privileged-action protection, auditability, and privacy-aware failure handling.

**Demonstrated skills:** Flutter development, access control, privacy features, and failure-aware workflow design

> https://github.com/vnnmnn03/TCC

#### 2. BeforeDue — Android Deadline & Expiration Tracker

**Role:** Android Developer · Product Owner (Milestone 1) · Coordinator (Milestone 2)  
**Period:** Sep. 2026–Dec. 2026  
**Technologies:** Kotlin, Jetpack Compose, Firebase/Cloud Firestore, Room Database

A team Android application for tracking expiration dates and return deadlines.

- Developed Firestore-backed item-management functionality
- Implemented owner-scoped data-access rules and tested authorization boundaries with separate user accounts
- Developed search, filtering, and sorting functionality
- Served as Product Owner during Milestone 1 and Coordinator during Milestone 2

**Security relevance:** User-scoped authorization and validation of data-access boundaries across separate accounts.

**Demonstrated skills:** Kotlin and Jetpack Compose development, Firebase integration, access-control testing, teamwork, and project coordination

> https://github.com/vnnmnn03/BeforeDue.

#### 3. C Entity Lifecycle & Memory-Safety Simulation

**Role:** Independent Project  
**Technologies:** C11, Make, AddressSanitizer, UndefinedBehaviorSanitizer

An independent C11 simulation exploring entity lifetimes and memory-safety concerns—an area of systems-level security where incorrect object lifetime handling can lead to memory errors.

- Implemented an entity-management design using `EntityHandle` values composed of slots and generations
- Applied deferred destruction: record deletion requests during updates and release memory after the update phase
- Incremented generations when reusing slots to prevent stale handles from referring to new entities
- Added tests for stale handles, repeated deletion, slot reuse, capacity growth, and behavior during iteration
- Separated intentionally unsafe Use-after-free and out-of-bounds examples from the normal build path

**Security relevance:** Memory-safety awareness, stale-handle prevention, defensive API design, and sanitizer-assisted detection of memory errors.

**Demonstrated skills:** C pointers and memory management, object-lifetime design, defensive API design, and sanitizer-assisted debugging

**Limitations:** The `unsafe` examples are intentionally vulnerable educational code and are not intended for production use.

> https://github.com/vnnmnn03/C_Memory_Safety_Entity_Simulation

#### 4. Android Account Deletion Study

**Role:** Independent Study · In Progress  
**Technologies:** Kotlin, Android, Room, Preferences DataStore, Instrumentation Testing

A reference Android application for investigating whether app-managed local test data remains after an account-deletion flow. The study uses synthetic profiles rather than real user data and focuses on privacy, data lifecycle, and the limits of deletion verification.

- Stores the same test profile in Room, Preferences DataStore, and a JSON file in the app cache
- Compares a baseline condition that deletes only Room data with a cleanup condition that clears all three locations
- Uses an `ArtifactProbe` to report `PRESENT`, `NOT_DETECTED`, or `ERROR` for each location
- Includes instrumentation tests for repeated deletion, reseeding, and verification through a new Repository instance

**Security relevance:** Examines residual-data risks and how an application can verify cleanup across selected app-managed storage locations.

**Scope and limitations:** The study covers the three app-managed locations that the application explicitly checks. It does not prove complete deletion of raw SQLite/WAL pages, filesystem remnants, system logs, backups, or data stored outside the app. `NOT_DETECTED` is not proof of secure or permanent erasure.

> https://github.com/vnnmnn03/Android_Account_Deletion_Study

#### Systems Programming & Operating Systems Projects

Completed coursework projects using C, Linux, Bash, Docker, QEMU, FUSE, and x86-64 Assembly. These projects provide systems-level foundations relevant to security, including process behavior, memory management, kernel/user-space interactions, and synchronization.

- Built a C mini-shell supporting process execution, pipelines, I/O redirection, and environment-variable management
- Implemented inter-process communication using pipes and shared memory
- Implemented a dynamic memory allocator using an implicit free list, best-fit placement, block splitting, and coalescing
- Built an L1 cache simulator to analyze memory traces and cache hit/miss behavior
- Worked with Linux system calls, a character-device driver, and a FUSE-based append-only file system
- Developed a POSIX-signal-based two-process application and analyzed and implemented x86-64 AT&T Assembly routines

**Publication note:** Some provided materials carry explicit restrictions on external sharing. I therefore do not link to or publish those restricted assignment repositories or course-provided files. This section summarizes the skills and implementation experience gained from the work.

> TBA
> 
> https://github.com/vnnmnn03/Operating_Systems

### Experience

#### UW–Madison Library Technology Group

**End User Computing / Library IT Support Technician** · Jun. 2026–Present

- Provide hardware, software, operating-system, and connectivity support for students, faculty, and staff across Windows and macOS environments
- Diagnose and troubleshoot workstation, application, and network issues; escalate complex incidents when needed
- Assist with user access, account requests, and permission workflows, including Active Directory maintenance
- Support software and hardware deployment, system updates, endpoint configuration, and IT asset management

#### The Creator’s Cottage

**Volunteer Full-Stack Mobile Developer** · Sep. 2025–Oct. 2025; Mar. 2026–Present

- Contribute to a community application built with Flutter/Dart and MySQL
- Implement account deletion, reporting, blocking, gallery moderation, and privacy features
- Develop media-deletion workflows with attention to retries, access control, and auditability

### Cybersecurity & Information Security Interests

My main direction is to build a strong foundation in cybersecurity and information security, especially in areas where software engineering, operating systems, and protection of user data intersect. Areas I am currently exploring include:

- **Application security:** secure design, authorization checks, input handling, and protection of sensitive operations
- **Identity & access management:** authentication, authorization, least privilege, and account/permission workflows
- **Mobile security & privacy:** local data storage, account lifecycle, privacy controls, and deletion behavior
- **Data protection:** retention, cleanup, residual-data risks, and auditability
- **Systems security foundations:** C memory safety, object lifetimes, Linux, and low-level software behavior
- **Security testing:** using tests and analysis tools to identify incorrect behavior and verify security-relevant assumptions

### Professional Development

- CompTIA Security+ — in progress
- Cisco CCNA — in progress

### Contact

- **Email:** [wwoo3@wisc.edu](mailto:wwoo3@wisc.edu)
- **GitHub:** [@vnnmnn03](https://github.com/vnnmnn03)

---

*This profile describes my own contributions and learning projects. Linked repositories remain subject to publication, ownership, and security review.*

---

## 🇰🇷 한국어

### 소개

위스콘신대학교 매디슨 캠퍼스에서 컴퓨터과학을 전공하고 있습니다. **현재 가장 큰 관심 분야는 사이버보안과 정보보안**이며, 특히 애플리케이션 보안, 계정·접근 관리(IAM), 모바일 보안, 개인정보 및 데이터 보호, 시스템 수준의 메모리 안전성에 관심이 있습니다. 단순히 기능을 구현하는 것을 넘어 소프트웨어와 시스템이 사용자·서비스·데이터를 어떻게 보호해야 하는지 이해하고, 이를 설계와 테스트에 반영하는 개발자를 지향합니다.

Kotlin/Android, Flutter/Dart, C/Linux 기반의 학교 및 개인 프로젝트를 통해 계정·데이터 삭제, 접근 권한 규칙, 감사 로그, 보안 저장소 테스트, 메모리 안전성 분석 등을 다뤄 왔습니다. 또한 UW–Madison Library Technology Group에서 Windows·macOS 엔드포인트 지원과 계정·사용자 권한 관련 업무를 수행하며 실제 사용자 환경의 IT 운영 경험을 쌓고 있습니다. 이러한 소프트웨어 개발 및 IT 지원 경험을 바탕으로 실무와 연결되는 보안 역량을 넓혀 가고 있습니다.

- **학력:** University of Wisconsin–Madison, B.S. Computer Sciences (2027년 12월 졸업 예정)
- **누적 GPA:** 3.66 / 4.00
- **주요 관심 분야:** 사이버보안 · 정보보안 · 애플리케이션 보안 · 계정 및 접근 관리 · 개인정보 및 데이터 보호 · 시스템 보안
- **이메일:** [wwoo3@wisc.edu](mailto:wwoo3@wisc.edu)

### 기술 스택

| 분야 | 기술 |
|---|---|
| 프로그래밍 언어 | C, C++, Java, Python, JavaScript, Kotlin, Dart, SQL, R, Bash |
| 모바일 및 UI | Flutter, Jetpack Compose, Android SDK, JavaFX |
| 데이터 및 백엔드 | Firebase, Cloud Firestore, Room Database, MySQL |
| 시스템 및 저수준 개발 | Linux, x86-64 Assembly, FUSE, QEMU, Valgrind |
| 보안 및 개인정보 보호 (프로젝트 경험) | 인증·인가, 사용자별 접근 제어, 계정·데이터 수명주기, 감사 로그, 보안 저장소 테스트, 메모리 안전성 분석 |
| 개발 및 운영 도구 | Git, Docker, PowerShell, Active Directory |
| 웹 | HTML, CSS |
| 전문성 개발 | CompTIA Security+ 준비 중 · Cisco CCNA 준비 중 |

### 주요 프로젝트 및 보안 관련 경험

아래 프로젝트는 사용자 계정과 데이터를 보호하고, 접근 경계를 검증하며, 시스템 수준에서 소프트웨어의 동작을 이해하려는 관심을 반영합니다.

#### 1. The Creator’s Cottage — Flutter 커뮤니티 애플리케이션

**역할:** Volunteer Full-Stack Mobile Developer  
**기간:** 2025년 9월–10월, 2026년 3월–현재  
**기술:** Flutter, Dart, MySQL

커뮤니티 애플리케이션의 계정 수명주기, 콘텐츠 관리 및 개인정보 보호 기능 개발에 참여했으며, 사용자 데이터와 권한이 필요한 작업을 안전하게 처리하는 데 중점을 두었습니다.

- 계정 삭제, 신고, 차단, 갤러리 모더레이션 및 개인정보 보호 기능 구현
- 반복 요청과 실패 복구 상황을 고려해 사용자 생성 미디어를 삭제하는 멱등성(idempotency) 및 재시도 가능한 워크플로 설계
- 파일 경로 제한(path confinement)과 dead-letter 처리를 통해 삭제 실패 및 재처리 흐름 고려
- capability-based access control, 관리자 추가 인증(step-up authentication), 감사 로그 및 secure-storage 테스트 관련 작업

**보안 관련성:** 사용자 데이터 수명주기, 접근 권한 경계, 관리자 권한 작업 보호, 감사 가능성 및 실패 상황의 개인정보 보호를 다뤘습니다.

**역량:** Flutter 앱 개발, 접근 제어, 개인정보 보호, 실패 복구를 고려한 설계

> https://github.com/vnnmnn03/TCC

#### 2. BeforeDue — Android 기한 및 유통기한 관리 애플리케이션

**역할:** Android Developer · Milestone 1 Product Owner · Milestone 2 Coordinator  
**기간:** 2026년 9월–12월  
**기술:** Kotlin, Jetpack Compose, Firebase/Cloud Firestore, Room Database

식품 등의 유통기한과 구매 물품의 반품 기한을 관리하는 Android 팀 프로젝트입니다.

- Firestore 기반 항목 관리 기능 개발
- 사용자별 데이터 접근을 제한하는 소유자(owner) 기반 접근 규칙을 구현하고, 별도 사용자 계정으로 접근 권한 경계를 검증
- 검색, 필터링 및 정렬 기능 개발
- Milestone 1에서 Product Owner, Milestone 2에서 Coordinator 역할 수행

**보안 관련성:** 사용자별 권한 규칙과 서로 다른 계정 간 데이터 접근 경계 검증을 다뤘습니다.

**역량:** Kotlin 및 Jetpack Compose 앱 개발, Firebase 연동, 접근 제어 테스트, 팀 협업 및 프로젝트 조율

> https://github.com/vnnmnn03/BeforeDue

#### 3. C Entity Lifecycle & Memory-Safety Simulation

**역할:** 독립 프로젝트  
**기술:** C11, Make, AddressSanitizer, UndefinedBehaviorSanitizer

C11 기반 시뮬레이션을 통해 엔티티의 수명주기와 메모리 안전성 문제를 탐구합니다. 객체 수명주기를 잘못 관리할 때 발생할 수 있는 메모리 오류를 이해하는 것은 시스템 보안의 기초와도 연결됩니다.

- slot과 generation을 사용하는 `EntityHandle` 기반 엔티티 관리 구조 구현
- 업데이트 중 삭제 요청을 기록하고 업데이트 단계 종료 후 메모리를 해제하는 deferred-destruction 방식 적용
- slot 재사용 시 generation을 변경해 오래된 handle이 새 객체를 잘못 참조하지 않도록 처리
- stale handle, 반복 삭제, slot 재사용, capacity 증가 및 iteration 중 동작을 확인하는 테스트 구성
- Use-after-free와 out-of-bounds를 재현하는 의도적 오류 예제를 일반 빌드 경로와 분리

**보안 관련성:** 메모리 안전성, 오래된 핸들(stale handle) 방지, 방어적 API 설계 및 sanitizer를 활용한 메모리 오류 탐지를 다룹니다.

**역량:** C 포인터 및 메모리 관리, 객체 수명주기 설계, 방어적 API 설계, sanitizer 기반 오류 분석

**한계:** `unsafe` 예제는 메모리 오류를 학습하기 위한 의도적 취약 코드이며 운영 환경에서 사용하면 안 됩니다.

> https://github.com/vnnmnn03/C_Memory_Safety_Entity_Simulation

#### 4. Android Account Deletion Study

**역할:** 독립 연구 프로젝트 · 진행 중  
**기술:** Kotlin, Android, Room, Preferences DataStore, Instrumentation Testing

Android 앱에서 계정 삭제 이후 앱이 관리하는 로컬 저장 위치에 테스트 데이터가 남는지 조사하기 위한 참조 앱입니다. 실제 사용자 데이터가 아닌 합성(synthetic) 프로필을 사용하며, 개인정보 보호와 데이터 수명주기, 삭제 검증의 한계를 살펴봅니다.

- 동일한 테스트 프로필을 Room, Preferences DataStore 및 앱 캐시의 JSON 파일에 저장
- Room 데이터만 삭제하는 기준 조건과 세 저장 위치를 정리하는 cleanup 조건 비교
- 저장 위치별 `ArtifactProbe`로 `PRESENT`, `NOT_DETECTED`, `ERROR` 상태 보고
- 반복 삭제, 재시드 및 새 Repository 인스턴스에서의 확인을 포함한 instrumentation test 작성

**보안 관련성:** 앱이 관리하는 저장 위치에 남을 수 있는 데이터 잔여 위험과 선택한 저장 위치에서 정리 여부를 검증하는 방법을 살펴봅니다.

**범위와 한계:** 이 프로젝트는 앱이 확인할 수 있도록 구현한 세 저장 위치를 대상으로 합니다. raw SQLite/WAL 페이지, 파일시스템 잔여물, 시스템 로그, 백업 또는 앱 외부 데이터까지 완전히 삭제되었다는 점을 증명하지 않습니다. `NOT_DETECTED`는 안전한 영구 삭제를 의미하지 않습니다.

> https://github.com/vnnmnn03/Android_Account_Deletion_Study

### 시스템 프로그래밍 및 운영체제 프로젝트

C, Linux, Bash, Docker, QEMU, FUSE 및 x86-64 Assembly를 활용한 수업 프로젝트를 수행했습니다. 프로세스 동작, 메모리 관리, 커널과 사용자 공간의 상호작용, 동기화 등 보안의 기반이 되는 시스템 수준의 개념을 익혔습니다.

- 프로세스 실행, 파이프라인, I/O redirection 및 환경변수 관리를 지원하는 C 기반 mini-shell 구현
- pipe와 shared memory를 이용한 프로세스 간 통신(IPC) 구현
- implicit free list, best-fit 배치, block splitting 및 coalescing을 사용하는 동적 메모리 할당기 구현
- 메모리 접근 trace와 cache hit/miss를 분석하는 L1 cache simulator 구현
- Linux system call, character-device driver 및 FUSE 기반 append-only 파일시스템 관련 실습
- POSIX signal 기반 2-process 프로그램과 x86-64 AT&T Assembly 분석 및 구현

**공개 범위:** 일부 제공 자료에 외부 공유 제한이 명시되어 있습니다. 따라서 해당 과제 저장소나 제공 파일은 공개 링크로 제공하지 않습니다. 위 내용은 학습 및 구현 경험의 요약입니다.

> TBA
> 
> https://github.com/vnnmnn03/Operating_Systems

### 경력

#### UW–Madison Library Technology Group

**End User Computing / Library IT Help Desk Technician** · 2026년 6월–현재

- Windows 및 macOS 환경에서 학생·교직원 대상 하드웨어, 소프트웨어, 운영체제 및 네트워크 연결 문제 지원
- 워크스테이션, 애플리케이션 및 네트워크 문제 진단·해결, 복잡한 이슈 에스컬레이션
- Active Directory를 포함한 사용자 접근, 계정 요청 및 권한 워크플로 지원
- 소프트웨어·하드웨어 배포, 시스템 업데이트, 엔드포인트 구성 및 IT 자산 관리 지원

#### The Creator’s Cottage

**Volunteer Full-Stack Mobile Developer** · 2025년 9월–10월, 2026년 3월–현재

- Flutter/Dart 및 MySQL 기반 커뮤니티 애플리케이션 개발 참여
- 계정 삭제, 신고, 차단, 갤러리 모더레이션 및 개인정보 보호 기능 구현
- 미디어 삭제 워크플로의 재시도 가능성, 접근 제어 및 감사 가능성을 고려한 개발

### 사이버보안 및 정보보안 관심 분야

저의 주된 관심 방향은 사이버보안과 정보보안의 탄탄한 기초를 쌓는 것입니다. 특히 소프트웨어 엔지니어링, 운영체제, 사용자 데이터 보호가 만나는 영역을 탐구하고 있습니다.

- **애플리케이션 보안:** 안전한 설계, 인가 검증, 입력 처리 및 민감 작업 보호
- **계정 및 접근 관리(IAM):** 인증, 인가, 최소 권한 원칙, 계정·권한 워크플로
- **모바일 보안 및 개인정보 보호:** 로컬 데이터 저장, 계정 수명주기, 개인정보 보호 기능 및 삭제 동작
- **데이터 보호:** 데이터 보존, 정리, 잔여 데이터 위험 및 감사 가능성
- **시스템 보안 기초:** C 메모리 안전성, 객체 수명주기, Linux 및 저수준 소프트웨어 동작
- **보안 테스트:** 테스트와 분석 도구를 활용해 잘못된 동작을 찾고 보안 관련 가정을 검증하는 방법

### 전문성 개발

- CompTIA Security+ — 준비 중
- Cisco CCNA — 준비 중

### 연락처

- **이메일:** [wwoo3@wisc.edu](mailto:wwoo3@wisc.edu)
- **GitHub:** [@vnnmnn03](https://github.com/vnnmnn03)

---

# 📋 예약 플랫폼 – 사용자/관리자 기반 예약 관리 시스템

<br>

## 목차

1. [개요](#개요)
2. [팀 소개](#팀-소개)   
3. [개발 일정](#개발-일정)   
4. [Tech Stack](#tech-stack)  
5. [화면 설계 (UI)](#화면-설계-ui)
6. [프로젝트 산출물](#프로젝트-산출물)  

<br><br>

## 개요

예약 플랫폼으로, 사용자와 관리자 양쪽을 지원하는 형태입니다.  
핵심 기능만 설계하여 서비스 운영에 필요한 기능을 구현했습니다.  

- 회원가입/로그인(JWT 기반 인증)  
- 서비스 상품 CRUD  
- 예약 생성/조회/취소  
- 실시간 1:1 채팅(WebSocket)  
- 사용자·관리자 역할 기반 권한 분리  
- Docker 환경 구성 및 AWS EC2 배포  

---

## 팀 소개

- **팀명**: 개인 프로젝트  
- **팀원**: 1인

---

## 개발 일정

- 2025.10.01 ~ 2025.11.15

---

## Tech Stack

| 항목 | 내용 |
|---|---|
| **Backend** | Java 17, Spring Boot, Spring Security, JWT, JPA|
| **Frontend** | React, Next.js, TailwindCSS |
| **Database** | MySQL |
| **Infra / DevOps** | Docker, AWS EC2, AWS ECR, AWS RDS |
| **협업 도구** | Git, GitHub |

---

## 화면 설계 (UI)

<details><summary> 화면 설계 모음
</summary>
<img width="1925" height="915" alt="2025-11-19 01 16 53" src="https://github.com/user-attachments/assets/8a7dc405-c5f0-448f-9955-f92b5e7c026c" />
<img width="1917" height="917" alt="2025-11-19 01 17 48" src="https://github.com/user-attachments/assets/66fa70c6-8c3d-480c-a2b8-0e5382d1d65f" />
<img width="1917" height="917" alt="2025-11-19 01 18 23" src="https://github.com/user-attachments/assets/05a7b9c1-a722-4cec-98f2-6de3f07634b7" />
<img width="1917" height="917" alt="2025-11-19 01 21 59" src="https://github.com/user-attachments/assets/68912f5a-13ee-40b2-b435-7e19217fee9f" />
<img width="1917" height="917" alt="2025-11-19 01 22 06" src="https://github.com/user-attachments/assets/233dc3c9-fd4f-49fc-8690-9a00af553546" />
<img width="1917" height="917" alt="2025-11-19 01 22 15" src="https://github.com/user-attachments/assets/b6800fd8-41c2-45c8-90d2-d349e100b012" />
<img width="1917" height="917" alt="2025-11-19 01 22 23" src="https://github.com/user-attachments/assets/1f2c1e2d-92d2-4996-b3ff-ecfd055d32ed" />
<img width="1917" height="917" alt="2025-11-19 01 22 30" src="https://github.com/user-attachments/assets/58b92c28-fed1-43d8-a3b5-15723670d72c" />
<img width="1917" height="917" alt="2025-11-19 01 22 34" src="https://github.com/user-attachments/assets/9726da12-d699-47cc-880e-855623665403" />
<img width="1917" height="917" alt="2025-11-19 01 23 15" src="https://github.com/user-attachments/assets/9891ba37-4262-420d-92c2-f0cf11cc984e" />
<img width="1917" height="917" alt="2025-11-19 01 27 12" src="https://github.com/user-attachments/assets/14177ea7-4c11-4645-a239-670ab8a8418e" />

<img width="1917" height="917" alt="2025-11-19 01 23 56" src="https://github.com/user-attachments/assets/a2abb566-1c3d-42e7-8ad2-96ad1d903c8e" />
<img width="1917" height="917" alt="2025-11-19 01 24 17" src="https://github.com/user-attachments/assets/33399813-2b65-4b19-9f11-f3cb2d41afd0" />
<img width="1917" height="917" alt="2025-11-19 01 24 56" src="https://github.com/user-attachments/assets/67f78573-3e4c-4e40-945a-089c97826702" />
<img width="1917" height="917" alt="2025-11-19 01 25 00" src="https://github.com/user-attachments/assets/e53eab9a-e752-47ec-b876-05885bcb7adf" />
<img width="1917" height="917" alt="2025-11-19 01 25 05" src="https://github.com/user-attachments/assets/b7c1976c-9a3f-403e-95a1-185d90aef92f" />
<img width="1917" height="917" alt="2025-11-19 01 25 09" src="https://github.com/user-attachments/assets/cde56d1d-cf5a-4a0b-862c-4c78bbbb24af" />
<img width="1917" height="917" alt="2025-11-19 01 25 15" src="https://github.com/user-attachments/assets/271d070a-6a00-4a9e-9eae-7d6c7be92db9" />
<img width="1917" height="917" alt="2025-11-19 01 25 18" src="https://github.com/user-attachments/assets/000e24d8-0199-442c-9feb-f1e370f1f360" />
<img width="1917" height="917" alt="2025-11-19 01 25 29" src="https://github.com/user-attachments/assets/dd852499-d645-4069-a0fe-d884573a8544" />
<img width="1917" height="917" alt="2025-11-19 01 27 15" src="https://github.com/user-attachments/assets/184e0ae8-8be8-4042-bbba-c83ea42992cf" />
</details>





## 프로젝트 산출물

### ⚙ 메뉴 구조

| 구분   | 메뉴           | 하위 기능                     |
|--------|----------------|-------------------------------|
| 사용자 | 회원가입       | 회원 가입                     |
| 사용자 | 로그인         | JWT 발급                      |
| 사용자 | 내 정보        | 정보 조회                      |
| 사용자 | 상품           | 목록 조회 / 상세 / 예약        |
| 사용자 | 예약           | 내 예약 목록 / 예약 상세       |
| 사용자 | 채팅           | 채팅방 목록 / 메시지 내역      |
| 관리자 | 로그인         | JWT 발급                      |
| 관리자 | 카테고리 관리  | 목록 / 추가 / 수정 / 삭제      |
| 관리자 | 상품 관리      | 목록 / 추가 / 수정 / 삭제      |
| 관리자 | 예약 관리      | 목록 / 상세 / 상태 변경        |
| 관리자 | 채팅 관리      | 채팅방 목록 / 메시지 내역      |

---

### ⚙ ERD

<img width="1212" height="560" alt="image" src="https://github.com/user-attachments/assets/3b9ed51b-a81f-4e40-aac5-383fdd146cda" />

---


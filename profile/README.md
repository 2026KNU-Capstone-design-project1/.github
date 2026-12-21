## 팀 소개

**종합설계프로젝트1 · 5팀 VIRNECT**

| 팀원 | 담당 |
| :--- | :--- |
| **김혜진** | ⚙️ 백엔드 |
| **이다은** | 🖥️ 프론트엔드 |
| **백연경** | 🤖 AI |
| **김세희** | 🤖 AI |

<div align="center">

# AI 스마트 안전관리 시스템

**현장 영상으로 위험을 찾고, 지도에서 확인하고, 조치 이력으로 남깁니다.**

2026 캡스톤디자인 1 · AI 기반 산업현장 위험성평가 및 안전관리 웹 플랫폼

[![Frontend](https://img.shields.io/badge/Frontend-2563EB?style=for-the-badge&logo=react&logoColor=white)](https://github.com/2026KNU-Capstone-design-project1/Capstone1-FE)
[![Backend](https://img.shields.io/badge/Backend-15803D?style=for-the-badge&logo=springboot&logoColor=white)](https://github.com/2026KNU-Capstone-design-project1/Capstone1-BE)
[![AI](https://img.shields.io/badge/AI-7C3AED?style=for-the-badge&logo=python&logoColor=white)](https://github.com/2026KNU-Capstone-design-project1/Capstone1-AI)

</div>

---

## 📌 프로젝트 소개

작업자가 현장에서 촬영한 영상을 올리면, AI가 영상 속 객체와 공간관계를 분석해 추락 위험 구간이나 방호조치가 미흡한 개구부 등 위험이 의심되는 장면을 찾습니다. 관리자는 3D 공장 지도에서 시설별 위험을 확인하고 담당자를 지정합니다. 작업자가 조치 상태를 기록하면, 관리자는 처리 이력과 위험성평가 보고서를 확인할 수 있습니다.

> **영상 업로드 → AI 탐지·평가 → 위험 확인 및 담당자 지정 → 현장 조치 → 이력·보고서 확인**

## 주요 기능

| 기능 | 시스템이 하는 일 |
| :--- | :--- |
| 📹 **현장 영상 자동 분석** | 작업자가 영상을 올리면 원본을 Amazon S3에 저장하고 백그라운드에서 분석을 시작합니다. YOLO로 위험과 관련된 객체를 탐지하고, 감지 장면과 탐지 영역을 저장합니다. |
| 🔍 **AI 위험성평가** | 탐지한 객체의 공간관계와 위험 유형별 규칙을 바탕으로 위험을 평가합니다. 관련 안전 기준을 검색해 판단 근거와 개선대책을 정리하고, 근거가 부족한 경우 추가 확인이 필요한 항목을 표시합니다. |
| 📄 **위험별 개별 보고서 자동 생성** | AI 분석 결과에서 새로운 위험 건을 등록할 때, 예상 재해 유형과 개선·안전 대책, 관련 기준을 담은 개별 위험성평가 보고서를 함께 생성합니다. |
| 📊 **월별 종합 보고서 자동 생성** | 매월 1일에 전월의 개별 보고서를 모아 위험 현황과 조치 이력을 정리한 종합 보고서를 생성합니다. 전월에 생성된 개별 보고서가 있는 경우에 실행됩니다. |
| 🚨 **고위험 문자 알림** | 신규 고위험 건이 저장되면 SOLAPI를 통해 문자 알림을 발송합니다. |
| 🛠️ **위험 배정과 조치 추적** | 관리자가 3D 공장 지도에서 시설별 위험을 확인해 담당자를 지정합니다. 작업자가 모바일에서 조치 상태를 갱신하면 변경 내역이 이력으로 남습니다. |

생성된 개별·종합 보고서는 관리자 웹에서 미리 보거나 PDF로 내려받을 수 있습니다.

## 시스템 구

<img width="3840" height="2160" alt="image" src="https://github.com/user-attachments/assets/d7654d79-1cfa-46df-a691-1e01a86d38e6" />


<details>
<summary><strong>🗄️ 데이터베이스 구조 (ERD)</strong></summary>

<img width="1765" height="1255" alt="image" src="https://github.com/user-attachments/assets/7a4955e3-0012-440e-a6a7-f09e9a411b35" />


</details>

## 기술 스택

| 영역 | 기술 |
| :--- | :--- |
| 🖥️ **Frontend** | ![JavaScript][js] ![React][react] ![Vite][vite] ![Tailwind CSS][tailwind] ![Three.js][three] ![React Three Fiber][r3f] ![React PDF][pdf] |
| ⚙️ **Backend** | ![Java 21][java] ![Spring Boot][spring] ![Spring Security][security] ![Spring Data JPA][jpa] ![PostgreSQL][postgres] ![Gradle][gradle] |
| 🤖 **AI** | ![Python][python] ![FastAPI][fastapi] ![Ultralytics YOLO][yolo] ![OpenCV][opencv] ![Ollama][ollama] ![Qwen3][qwen] ![RAG][rag] |
| 🔌 **외부 연동** | ![Anthropic Claude][claude] ![SOLAPI][solapi] |
| ☁️ **인프라·배포** | ![Amazon S3][s3] ![Amazon EC2][ec2] ![Docker][docker] ![GitHub Actions][actions] |

## 저장소

| 저장소 | 담당 영역 |
| :--- | :--- |
| [🖥️ **Capstone1-FE**](https://github.com/2026KNU-Capstone-design-project1/Capstone1-FE) | 관리자 대시보드, 작업자 모바일 웹, 2D·3D 지도, PDF 화면 |
| [⚙️ **Capstone1-BE**](https://github.com/2026KNU-Capstone-design-project1/Capstone1-BE) | 인증, 영상 저장·분석 연동, 위험·조치 관리, 문자 알림 및 보고서 API |
| [🤖 **Capstone1-AI**](https://github.com/2026KNU-Capstone-design-project1/Capstone1-AI) | 영상 전처리, YOLO 탐지, 공간관계 규칙, RAG 기반 위험성평가 |

[js]: https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black
[react]: https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB
[vite]: https://img.shields.io/badge/Vite-6346C9?logo=vite&logoColor=white
[tailwind]: https://img.shields.io/badge/Tailwind%20CSS-164E63?logo=tailwindcss&logoColor=67E8F9
[three]: https://img.shields.io/badge/Three.js-222222?logo=threedotjs&logoColor=white
[r3f]: https://img.shields.io/badge/React%20Three%20Fiber-263A56?logo=react&logoColor=61DAFB
[pdf]: https://img.shields.io/badge/React%20PDF-6C3AA0?logo=react&logoColor=white
[java]: https://img.shields.io/badge/Java%2021-9A451C?logo=openjdk&logoColor=white
[spring]: https://img.shields.io/badge/Spring%20Boot-376C25?logo=springboot&logoColor=white
[security]: https://img.shields.io/badge/Spring%20Security-376C25?logo=springsecurity&logoColor=white
[jpa]: https://img.shields.io/badge/Spring%20Data%20JPA-376C25?logo=spring&logoColor=white
[postgres]: https://img.shields.io/badge/PostgreSQL-336791?logo=postgresql&logoColor=white
[gradle]: https://img.shields.io/badge/Gradle-143D3D?logo=gradle&logoColor=white
[python]: https://img.shields.io/badge/Python-306998?logo=python&logoColor=white
[fastapi]: https://img.shields.io/badge/FastAPI-00796B?logo=fastapi&logoColor=white
[yolo]: https://img.shields.io/badge/Ultralytics%20YOLO-4932A8?logo=ultralytics&logoColor=white
[opencv]: https://img.shields.io/badge/OpenCV-3949AB?logo=opencv&logoColor=white
[ollama]: https://img.shields.io/badge/Ollama-222222?logo=ollama&logoColor=white
[qwen]: https://img.shields.io/badge/Qwen3%204B-5B42B4
[rag]: https://img.shields.io/badge/RAG-53437B
[claude]: https://img.shields.io/badge/Anthropic%20Claude-96513D?logo=claude&logoColor=white
[s3]: https://img.shields.io/badge/Amazon%20S3-41752B
[solapi]: https://img.shields.io/badge/SOLAPI-245C7C
[ec2]: https://img.shields.io/badge/Amazon%20EC2-A84F11
[docker]: https://img.shields.io/badge/Docker-1B61A8?logo=docker&logoColor=white
[actions]: https://img.shields.io/badge/GitHub%20Actions-1D5FAF?logo=githubactions&logoColor=white

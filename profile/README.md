<div align="center">
  <img src="./taki-banner.svg" alt="TAKI — Threat Analysis & Knowledge Intelligence" width="100%" />

  <h3>설계서엔 있는데, 코드엔 없는 보안 통제를 찾습니다.</h3>
  <p>TAKI는 설계 문서와 소스코드를 함께 읽는 프로젝트 맞춤형 AI 보안 진단 에이전트입니다.</p>

  <p>
    <a href="#how-it-works">진단 흐름</a> ·
    <a href="#getting-started">시작하기</a> ·
    <a href="#repositories">저장소</a> ·
    <a href="#meet-the-pack">팀 소개</a>
  </p>
  <sub>Built by Team 너의 취약점은</sub>
</div>

<br />

<video src="https://github.com/user-attachments/assets/88a198a5-5dde-49bd-9c9d-98cd719bf61a" controls muted width="100%"></video>

## Why TAKI?

정적 분석 도구(SAST)는 알려진 취약 패턴과 코드 규칙을 찾는 데 강합니다. 하지만 프로젝트마다 다른 보안 요구사항은 규칙으로 미리 정의하기 어렵고, 코드에 반영됐는지 확인하려면 여러 파일과 함수, 호출 관계를 함께 봐야 할 때가 많습니다.

- 회원 삭제는 관리자만 수행할 수 있어야 한다.
- 고객정보를 조회할 때는 요청자의 접근 권한을 확인해야 한다.
- 응답에 포함되는 개인정보는 정해진 기준에 따라 마스킹해야 한다.

TAKI는 이런 요구사항을 설계 문서와 보안 가이드라인에서 진단 기준으로 도출하고, API 진입점부터 호출 경로와 데이터 흐름을 따라가며 구현 여부를 점검합니다. SAST를 대신하는 도구가 아닙니다. Semgrep·CodeQL의 경고를 진단에 함께 활용하고, 프로젝트 요구사항과 코드 문맥이 있어야 판단할 수 있는 부분을 보완합니다.

## Features

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>Project-specific Diagnosis</strong><br />
      설계 문서와 보안 가이드라인에서 프로젝트별 보안 요구사항을 도출해 진단 기준으로 사용합니다. 설계 문서가 없으면 코드 관행과 엔진 기본 통제로 진단합니다.
    </td>
    <td width="50%" valign="top">
      <strong>Code Context Analysis</strong><br />
      API 호출 관계와 데이터 흐름을 따라 진단에 필요한 코드 문맥을 구성하고, 필요한 코드 근거를 추가로 탐색합니다.
    </td>
  </tr>
  <tr>
    <td valign="top">
      <strong>SAST + LLM</strong><br />
      Semgrep·CodeQL 경고를 점검 항목에 연결해 프로젝트 문맥과 함께 AI 점검에 활용합니다.
    </td>
    <td valign="top">
      <strong>Evidence Verification</strong><br />
      AI 판정의 근거를 소스코드와 대조하고 누락·결함 판정을 다시 검토합니다. 근거를 확인하지 못한 항목은 안전한 것으로 판정하지 않습니다.
    </td>
  </tr>
  <tr>
    <td valign="top">
      <strong>Reports & Recheck</strong><br />
      이슈마다 수정 위치와 수정 제안 코드, 확인 방법을 제공하고, 코드 수정 후 재진단으로 개선 여부를 확인합니다.
    </td>
    <td valign="top">
      <strong>GitHub & CI</strong><br />
      Pull Request가 열리면 자동으로 진단하고, CI에는 프로젝트 정책에 따른 배포 판정(Quality Gate)을 제공합니다.
    </td>
  </tr>
</table>

## How It Works

<p align="center">
  <img src="./assets/diagrams/diagnosis-flow.svg" alt="설계 문서(선택), 소스코드, SAST 결과(선택)를 입력으로 진단 기준 도출, 코드 문맥 분석, AI 점검, 근거 검증을 거쳐 리포트를 만들고, 개발자가 코드를 수정한 뒤 재진단하는 흐름" width="100%" />
</p>

설계 문서에서 도출한 규칙은 사람이 승인한 것만 진단 기준에 들어갑니다. TAKI는 수정 방안을 제안할 뿐 코드를 직접 수정하지 않습니다. `누락 의심`은 확정이 아니고(공통 처리 코드에 통제가 있을 수 있음), `검증 불충분`은 안전하다는 뜻이 아닙니다. 판정 상태와 위험도·배포 판정 기준은 [Engine Results](https://github.com/what-is-your-vulnerability/Threat-Analysis-Knowledge-Intelligence/blob/dev/docs/results.md)에 있습니다.

## Security Coverage

- **핵심 진단**: 인젝션 · 접근 통제 누락 · 고객정보 과다 노출 · 개인정보 보호 처리 누락
- **추가 진단**: 클라이언트 값 신뢰 · 업무 흐름·상태 전이 · 인증·비밀값 · XSS · 암호 강도 · OS 명령 삽입 · 코드 오류
- **지원 언어**: Java(Spring, Servlet, MyBatis)에서 API 진입점 추출과 호출 경로 분석을 지원합니다. TypeScript, JavaScript, C, Pro*C, Python은 이 분석을 지원하지 않아, 코드 묶음을 직접 지정(`--slices`)해야 AI 점검을 실행할 수 있습니다.

암호 강도, OS 명령 삽입, 코드 오류 등 일부 유형은 SAST 경고가 있을 때만 AI가 판정합니다. 상세 범위는 [Supported Scope](https://github.com/what-is-your-vulnerability/Threat-Analysis-Knowledge-Intelligence#supported-scope)에 있습니다.

> [!IMPORTANT]
> 진단 중에 코드 일부와 설계 문서, 가이드라인이 설정한 LLM·임베딩 API로 전송됩니다. 비밀값은 정해진 패턴으로 마스킹해 보내지만 모든 민감정보를 가리지는 않습니다. Semgrep 공개 규칙과 CodeQL의 사용 조건을 포함한 내용은 [Security & Limitations](https://github.com/what-is-your-vulnerability/Threat-Analysis-Knowledge-Intelligence#security--limitations)를 확인해 주세요.

## Getting Started

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>Web</strong><br />
      GitHub 저장소 연동부터 PR 자동 진단, 취약점 검토와 재진단까지 웹에서 진행합니다.<br /><br />
      <sub>서비스 접근 권한 필요 · <a href="https://github.com/what-is-your-vulnerability/taki-server">TAKI Server</a> · <a href="https://github.com/what-is-your-vulnerability/taki-front">TAKI Frontend</a></sub>
    </td>
    <td width="50%" valign="top">
      <strong>CLI / TUI</strong><br />
      서버 없이 엔진만 설치해 로컬에서 소스코드와 설계 문서를 진단합니다.<br /><br />
      <sub>설치 파일과 LLM API 설정 필요 · <a href="https://github.com/what-is-your-vulnerability/Threat-Analysis-Knowledge-Intelligence#quick-start">TAKI Engine Quick Start</a></sub>
    </td>
  </tr>
</table>

TAKI 웹 서비스는 접근 제어가 적용된 환경에서 운영하며 공개 주소는 제공하지 않습니다. CLI 설치 파일은 별도로 전달합니다.

## Repositories

<p align="center">
  <img src="./assets/diagrams/system-overview.svg" alt="웹 사용자는 TAKI Frontend와 TAKI Server를 거치고, GitHub PR과 CI는 TAKI Server로 진단을 요청합니다. Server의 Worker가 TAKI Engine을 실행하고, 터미널에서는 CLI·TUI로 Engine을 직접 실행합니다. Engine은 외부 LLM API를 호출합니다." width="100%" />
</p>

| 저장소 | 역할 | 주요 기술 |
|---|---|---|
| [TAKI Engine](https://github.com/what-is-your-vulnerability/Threat-Analysis-Knowledge-Intelligence) | AI 기반 보안 진단 엔진과 CLI/TUI(`taki`) | Python · LangGraph · Textual · Semgrep · CodeQL |
| [TAKI Server](https://github.com/what-is-your-vulnerability/taki-server) | 진단 작업 관리, REST API, GitHub App·CI 연동 | Python · FastAPI · PostgreSQL |
| [TAKI Frontend](https://github.com/what-is-your-vulnerability/taki-front) | 진단 실행과 취약점 검토를 위한 웹 인터페이스 | Vue 3 · TypeScript · Vite |

세 저장소는 현재 비공개이며, 접근 권한이 있어야 열립니다. 진단 원리는 Engine, 서비스 운영 구조는 Server, 실제 화면과 사용 흐름은 Frontend README에서 볼 수 있습니다.

## Meet the Pack

취약점 탐지견 TAKI를 키우는 다섯 명의 팀, **너의 취약점은**입니다.

<table>
  <tr>
    <td width="33%" align="center" valign="top">
      <img src="./assets/team/chief-handler.svg" alt="Chief Handler 아이콘" width="72" /><br />
      <strong>정회륜</strong><br />
      Chief Handler<br /><sub>PM</sub><br /><br />
      <sub>프로젝트 방향성과 실행 전략을 세우고, 산출물 관리와 프론트엔드 설계·구현, 품질 검증을 이끌었습니다.</sub><br /><a href="https://github.com/superjoung"><sub>@superjoung</sub></a>
    </td>
    <td width="33%" align="center" valign="top">
      <img src="./assets/team/engine-breeder.svg" alt="Engine Breeder 아이콘" width="72" /><br />
      <strong>김기현</strong><br />
      Engine Breeder<br /><sub>BE</sub><br /><br />
      <sub>API 서버·Worker·진단 엔진·CLI의 핵심 아키텍처를 설계·구현하고, 시스템 최적화와 UI/UX 고도화를 이끌었습니다.</sub><br /><a href="https://github.com/zzl-hyun"><sub>@zzl-hyun</sub></a>
    </td>
    <td width="33%" align="center" valign="top">
      <img src="./assets/team/kennel-master.svg" alt="Kennel Master 아이콘" width="72" /><br />
      <strong>이현정</strong><br />
      Kennel Master<br /><sub>Infra</sub><br /><br />
      <sub>인프라 아키텍처와 CI/CD 파이프라인, 벤치마크 데이터셋을 구축하고, 백엔드 개발·기술 설계·문서화·QA에 기여했습니다.</sub><br /><a href="https://github.com/dlkara"><sub>@dlkara</sub></a>
    </td>
  </tr>
  <tr>
    <td width="33%" align="center" valign="top">
      <img src="./assets/team/visual-groomer.svg" alt="Visual Groomer 아이콘" width="72" /><br />
      <strong>신소영</strong><br />
      Visual Groomer<br /><sub>FE</sub><br /><br />
      <sub>초기 사용자 경험과 화면 구조를 설계하고, 기능 검증으로 서비스 품질을 점검했습니다.</sub><br /><a href="https://github.com/shinsoyoung1085-netizen"><sub>@shinsoyoung1085-netizen</sub></a>
    </td>
    <td width="33%" align="center" valign="top">
      <img src="./assets/team/ai-trainer.svg" alt="AI Trainer 아이콘" width="72" /><br />
      <strong>전상진</strong><br />
      AI Trainer<br /><sub>AI</sub><br /><br />
      <sub>진단 성능 검증과 개선 실험을 이끌고, 정량 분석을 바탕으로 AI 진단 로직을 고도화했습니다.</sub><br /><a href="https://github.com/sjjeon0925"><sub>@sjjeon0925</sub></a>
    </td>
    <td width="33%" align="center" valign="top">
      <img src="./assets/team/taki.svg" alt="Chief Sniffing Officer 아이콘" width="72" /><br />
      <strong>타키</strong><br />
      Chief Sniffing Officer<br /><sub>수석 탐지견</sub><br /><br />
      <sub>숨겨진 여섯 번째 팀원. 설계 문서와 코드에서 수상한 흔적을 따라가 어디가 왜 위험한지, 어떻게 고치면 되는지 알려 줍니다.</sub>
    </td>
  </tr>
</table>

---

<div align="center">
  <sub>TAKI · Threat Analysis &amp; Knowledge Intelligence<br />SKALA Final Project · © 2026 Team 너의 취약점은</sub>
</div>

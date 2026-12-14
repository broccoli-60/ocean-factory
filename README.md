<h1 align="center">Ocean Factory · AI 에이전트 팀</h1>

<p align="center">
  열차 네트워크의 설계 · 시험 · 문서 · 보안 업무를 <b>사람 2명 + AI 14명</b>의 계층형 에이전트 팀이 나눠 수행하도록 바꾼 프로젝트
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Claude-Agent%20Team-191919?logo=anthropic&logoColor=white" alt="Claude">
  <img src="https://img.shields.io/badge/Local%20LLM-Gemma%20%2B%20llama.cpp-4285F4" alt="Local LLM">
  <img src="https://img.shields.io/badge/Node.js-tool%20server-339933?logo=nodedotjs&logoColor=white" alt="Node.js">
  <img src="https://img.shields.io/badge/PowerShell-tools-5391FE?logo=powershell&logoColor=white" alt="PowerShell">
  <img src="https://img.shields.io/badge/Knowledge-RAG%20%E2%86%92%20Ontology-0E8A5F" alt="Knowledge">
</p>

## 한눈에 보기

| | |
|---|---|
| **무엇을** | 메일로 들어온 업무를 총괄 AI(MUNO)가 나눠 파트별 AI에게 맡기고, 결과를 검사해 사람에게 보고하는 AI 팀 운영 체계와 보드 |
| **왜** | 열차 네트워크 담당이 2명뿐이라 설계 · 설정 · 시험 · 문서를 외부 SI 업체에 맡겨 왔고, 시간과 비용이 들면서 노하우는 회사에 남지 않았음 |
| **어떻게** | 사람(승인) → MUNO(분배 · 검증) → 파트장 4명(작업 준비) → 파트원 9명(전용 툴 실행)의 4계층 구조. 직접 만든 툴([TCN BlueWhale](https://github.com/broccoli-60/tcn-bluewhale), [WOVEN](https://github.com/broccoli-60/woven) 등)을 파트원이 스크립트로 돌림 |
| **성과** | 네트워크 설계 약 6개월 → 약 1개월, 기술 문서 약 3개월 → 약 1주 (사내 AI 서포터즈 대상 수상 과제) |
| **개발** | 2인 공동 개발 (팀 선임 TL), [역할 상세](#맡은-역할) |

## 화면

### 1. 에이전트 팀 보드

사람(Master)이 맨 위에, 그 아래 총괄 AI MUNO(문어), 파트장 3명과 파트원들이 조직도 형태로 놓입니다. 에이전트마다 역할, 연결된 툴, 상태(작업 중 · 대기 · 막힘 · 완료), 진행률이 보입니다. 처음 만든 툴이 BlueWhale(고래)이어서 팀원을 모두 바다 생물과 픽셀 캐릭터로 그렸고, 그래서 이름이 Ocean Factory가 됐습니다.

![에이전트 팀 보드](docs/images/board.png)

### 2. 메일 한 통이 보고가 되기까지 (MUNO 협업 흐름)

"신규 VLAN 추가 및 SFD 반영 요청" 메일이 들어오면 MUNO가 메일을 분석해 협업 순서를 정하고, 디자인 파트에 VLAN 시험을 맡깁니다. 파트장이 스크립트를 써서 파트원에게 넘기고, 산출물이 올라오면 MUNO가 검증합니다. 부족하면 보완 사항을 적어 다시 내려보내고, 통과하면 문서 파트로 넘겨 SFD에 반영한 뒤 모든 Master에게 보고서를 보냅니다. (2.5배속, 화면의 이름은 모두 예시 값)

![MUNO 협업 흐름](docs/images/muno_flow.gif)

## 구조

```mermaid
flowchart TD
  H["Layer 4 · 사람 (Master 2명)<br/>업무 지시 · 검토 · 승인"] -- "메일 / 웹 보드" --> M
  M["Layer 3 · MUNO<br/>업무 분배 · 결과 검증 · 보고 · 팀 문서 학습"] -- "파트별 지시서" --> L
  L["Layer 2 · 파트장 4명<br/>Design · Test · Document · Cyber Security<br/>지시서 → 레시피 기반 스크립트"] -- "스크립트" --> W
  W["Layer 1 · 파트원 9명<br/>전용 툴 실행 → 산출물"] -- "산출물" --> L
  L -- "검토 요청" --> M
  M -- "기준 미달 → 보완 지시 (최대 5회)" --> L
  M -- "통과 → 보고" --> H
```

| 파트 | 하는 일 | 쓰는 툴 |
|---|---|---|
| Design | 네트워크 설계, 스위치 설정 파일 · 열차 정보 파일 생성 | [WOVEN](https://github.com/broccoli-60/woven) |
| Test | 통신 시험, 실제 열차 데이터 패킷 확인 · 분석 | [TCN BlueWhale](https://github.com/broccoli-60/tcn-bluewhale) |
| Document | 기술 문서 · 시험 문서 작성, 표준 조항 대조 검증 | Word · Excel · PowerPoint 자동화 |
| Cyber Security | 스위치 설정을 읽어 보안 점검 항목과 대조 (사전 평가) | RailGuard |

![Before / After](docs/images/before_after.png)

## 주요 설계 포인트

**사람은 맡기고 승인만**
- 일을 나누고 수행하고 검사하는 것은 AI 팀, 사람은 마지막 승인만 합니다.
- 보드 변경은 L1 / L2 / L3 승인 레벨로 나눠, 팀 규칙이나 메일 설정 같은 변경은 Master만 승인합니다.
- 모든 일은 한 줄 기록(history)으로 남기고, 추가만 가능한 해시 사슬로 묶어 고칠 수 없게 했습니다.

**스스로 검사하고, 스스로 멈추는 AI**
- MUNO는 결과가 기준에 못 미치면 고칠 점을 적어 다시 시키고, 5번 해도 안 되면 멈추고 사람에게 알립니다.
- 모르는 값은 추측해서 쓰지 않고 "확인 필요"로 남기고, 시험을 못 했으면 멈추지 않고 "시험하지 못함"으로 적어 올립니다.

**레시피로 쌓이는 노하우 · 적게 드는 비용**
- 파트장은 이미 있는 레시피(스크립트 틀)가 있으면 그것으로 스크립트를 만들고, 새 작업은 끝난 뒤 레시피로 남깁니다.
- 파트장과 파트원은 필요한 만큼만 크레딧을 쓰도록 역할을 좁혔고, 에이전트별 모델 · 토큰 · 비용은 보드의 PAYDAY에서 봅니다.

**밖으로 나가지 않는 AI**
- 팀을 움직이는 두뇌와 툴 개발은 Claude, 회사 밖으로 낼 수 없는 고객 자료는 사내 서버의 Local LLM(Gemma, llama.cpp)이 읽습니다.
- 모델 선택 기준: 회사에서 써도 되는 라이선스, 서버 GPU 한 장에 들어가는 크기, 한국어 · 영어 문서 모두 처리.
- 파인튜닝은 쓰지 않았습니다. 조항 번호나 숫자를 그럴듯하게 지어낼 수 있고, 근거를 댈 수 없고, 문서가 개정될 때마다 다시 학습해야 하기 때문입니다. 대신 모델은 그대로 두고 읽을 자료를 제대로 정리해 넣는 쪽을 택했습니다.

**사내 서버**
- 처음 보드는 브라우저 한 곳에만 저장돼 둘이 같은 화면을 볼 수 없었습니다. 그래서 사내 리눅스 PC 한 대를 서버로 삼아 로그인, DB 저장, 승인 기록, 메일 수신, 실시간 갱신, 매일 백업을 갖춘 백엔드를 단계별로 붙였습니다.
- 접속은 사설 통로로만 열어, 사외에서도 PC나 모바일로 팀 전체를 볼 수 있고 허락된 사람만 들어옵니다.

## 기술적으로 어려웠던 점

### 1. 문서를 읽지 못하는 Local LLM: LLM → RAG → Graph RAG → 온톨로지

보안 자료를 외부 AI에 보낼 수 없어 사내 서버에 모델을 올렸지만, 튜닝 없이 문서를 바로 읽게 하니 해석을 거의 못 했습니다. 문서를 조각내 검색하는 RAG로 바꿔도 조각의 앞뒤 문맥을 몰라 같은 문제가 이어졌고, 표 · 그림 · 항목의 관계를 통째로 잡는 Graph RAG를 거쳐, 지금은 문서의 종류와 개념 · 관계 · 규칙을 정해 두는 온톨로지로 넘어왔습니다. 문서 질의 정답률은 현재 약 93%이고 목표는 98%입니다. 그 차이 때문에 사람의 승인을 남겨 두었습니다.

![AI 지식 구조의 진화](docs/images/knowledge_evolution.png)

### 2. 사람이 쓰던 툴을 AI가 쓰는 툴로

처음 만든 툴들은 사람이 화면에서 버튼을 누르도록 만들어져 있어 AI가 쓸 수 없었습니다. 툴마다 화면 없이 돌아가는 실행 경로(PowerShell 스크립트)를 만들고, 결과 파일을 정해진 폴더로 내보내게 고쳤습니다. 보드 옆의 도구 서버(Node, 외부 패키지 없음, localhost 전용)가 스크립트를 실행하고 시간 제한 · 중지 · 산출물 수집을 맡습니다.

### 3. MUNO가 매번 읽는 양을 줄이는 메모리 구조

MUNO가 일을 받을 때마다 팀 문서 전체를 읽으면 비용과 시간이 커집니다. 그래서 문서 서버의 폴더를 "누가 쓰는가"로 나누고, 매번 읽는 것(역할 · 팀 규칙 · 카드 목록)과 필요할 때만 읽는 것(문서 카드 · 툴 카드 상세 · 영향 범위 표)을 구분했습니다. 팀 전체 경험을 담는 메모리는 토큰 상한을 두고, 일의 기록은 AI가 읽지 않는 한 줄 로그로만 쌓습니다.

## 맡은 역할

| 영역 | 내용 |
|---|---|
| 팀 구조 설계 | 4계층 구조, 파트 · 역할 · 승인 레벨, 레시피와 메모리 폴더 구조 |
| 보드 | 에이전트 팀 보드(조직도, 상태, 승인, 보고, PAYDAY, 서버 시트)와 MUNO 협업 흐름 애니메이션 |
| 툴 연동 | 도구 서버, BlueWhale · WOVEN · Office 실행 스크립트 |
| 지식 구조 | 문서 카드 · 툴 카드 · 영향 범위 맵 등 MUNO 지식 구조 |

## 기술 스택

- **AI**: Claude (팀 두뇌 · 스크립트 작성 · 툴 개발), Gemma + llama.cpp (사내 Local LLM)
- **보드**: HTML · CSS · JavaScript 단일 파일, 픽셀 아트 캐릭터
- **도구 서버**: Node.js (외부 패키지 없음), PowerShell, Office COM 자동화
- **지식**: RAG → Graph RAG → 온톨로지, Markdown 문서 카드

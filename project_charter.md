# Mini Project Charter — SayitBetter

> English Rephrase Lab \| 문서 버전: v2.1 \| 2026-11-29

## 1. 프로젝트 개요 (Project Summary)

| 항목                | 정의                                           |
|---------------------|------------------------------------------------|
| 프로젝트명          | SayitBetter (English Rephrase Lab)             |
| 프로젝트 유형       | 협업형 교육용 미니 프로젝트                    |
| 목적                | 개인 학습 및 기술 역량 향상                    |
| 상업적 목적         | 없음                                           |
| 팀 구성             | 부트캠프 수강생 2명                            |
| 현재 개발 단계      | v0.2.0 Interactive Prototype                   |
| 핵심 기능           | 영어 문장 재표현 및 한국어의 영어 번역·톤 변환 |
| 입력 언어           | 영어, 한국어                                   |
| 출력 언어           | 영어                                           |
| 출력 모드           | Natural Conversation, Business English         |
| 개발 방식           | Vibe Coding + 직접 구현 및 커스터마이징        |
| Frontend            | HTML, Bootstrap 5, Custom CSS                  |
| Frontend Logic      | Vanilla JavaScript                             |
| Backend             | Python, Flask (제안 기술)                      |
| LLM Provider        | Gemini API 우선 검토, 최종 선정 별도 승인      |
| API 비용 정책       | Free Tier 우선, 유료 전환 시 공동 승인         |
| 최초 기능 완성 버전 | v1.0.0                                         |
| 대화 맥락           | 초기 MVP 제외                                  |
| 실행 환경           | Localhost                                      |
| 협업 도구           | Git, GitHub                                    |
| 저장소 공개 범위    | 초기 Private                                   |
| 개발 전략           | 반복적·버전 기반 개발                          |
| 공개 서비스 배포    | 범위 제외                                      |

## 2. 프로젝트 배경 (Project Background)

두 명의 부트캠프 수강생이 웹 개발 및 AI 관련 기술을 학습하고 있다. 본 프로젝트는 학습한 기술을 실제 협업 환경에 적용하고 LLM API 연동을 경험하기 위한 기회이다.

AI의 도움으로 초기 애플리케이션 구조를 마련하되, 생성된 코드를 직접 이해하고 수정하며 테스트하고 개선한다.

## 3. 프로젝트 목적 (Project Purpose)

본 프로젝트는 교육 및 개인 학습만을 목적으로 한다. 상업적·재무적·사업적 목표는 없다. 상용 제품 개발보다 기술 지식과 협업 개발 역량 향상을 우선한다.

## 4. 프로젝트 콘셉트 (Project Concept)

사용자가 영어 또는 한국어 문장이나 짧은 문단을 입력하면 동일한 의미를 담은 두 가지 영어 표현을 생성한다.

- 영어 입력: 원문을 두 가지 영어 스타일로 재표현한다.
- 한국어 입력: 원문의 의미를 영어로 번역하면서 두 가지 스타일에 맞게 표현한다.
- Natural Conversation: 일상 대화에 적합한 자연스럽고 친근한 영어.
- Business English: 업무상 소통에 적합한 명확하고 전문적이며 정중한 영어.

두 출력 모두 원문의 의미, 사실관계, 불확실성 및 의사소통 의도를 보존해야 한다. 한국어에서 생략된 주어, 관계, 맥락 등을 근거 없이 확정하지 않는다.

예시 (설명용이며 실제 API 출력이 아님):

| 입력                               | Natural Conversation                     | Business English                                                     |
|------------------------------------|------------------------------------------|----------------------------------------------------------------------|
| How far are you with your JS code? | How's your JavaScript code coming along? | Could you give me an update on your JavaScript development progress? |
| 내일까지 완료할 수 있을 것 같아요. | I think I can finish it by tomorrow.     | I expect to be able to complete it by tomorrow.                      |

## 5. 학습 목표 (Learning Objectives)

### Frontend Development

- HTML 문서 구조
- Bootstrap 컴포넌트 및 반응형 Grid
- Custom CSS, Flexbox 및 Grid
- 반응형 디자인
- JavaScript 변수, 배열, 객체, 함수 및 조건문
- DOM 조작 및 이벤트 처리
- 화면 상태 관리
- Fetch API 및 JSON

### Backend & AI Integration

- Frontend와 Backend 간 통신
- HTTP 요청 및 응답
- Flask 및 API Endpoint
- LLM API 연동
- Prompt Engineering
- 구조화된 출력 처리 및 검증
- 기본적인 할루시네이션 완화 및 번역 품질 평가
- API Key 관리, 토큰 사용량 및 비용 이해

### Collaborative Development

- Git 및 GitHub
- Feature Branch, 의미 있는 Commit, Pull Request
- 상호 코드 리뷰 및 Merge Conflict 해결
- Version Tagging 및 CHANGELOG 관리
- Issue, Backlog, Decision Log 및 SVP Log 관리

## 6. 초기 MVP 범위 (Initial MVP Scope)

최초 기능 완성 버전인 v1.0.0에는 다음 기능을 포함한다.

- 영어 및 한국어 텍스트 입력
- LLM을 통한 입력 언어 해석 및 영어 재표현 또는 번역
- Natural Conversation 및 Business English 결과 생성
- Rephrase 버튼
- 초기 화면에서 결과 카드 숨김, 유효한 요청의 처리 성공 후 두 카드 표시
- 각 결과의 독립적인 Copy 버튼
- Clear 버튼을 통한 입력·결과·화면 상태 초기화
- 빈 입력 및 입력 길이 등 기본 입력 검증
- Loading 표시 및 처리 중 중복 요청 방지
- 기본 오류 처리
- 반응형 인터페이스
- LLM API 연동 및 구조화된 JSON 응답 처리
- 영어 재표현 및 한국어 번역의 기본 품질 테스트
- 로컬 실행 안내 문서

### LLM 처리 및 비용 원칙

- 정상적인 사용자 제출 1건당 LLM API 호출 1회를 목표로 두 영어 결과를 함께 생성한다.
- 별도의 언어 감지 API 또는 번역 API를 추가하지 않는다.
- 각 요청은 이전 대화 기록 없이 독립적으로 처리한다.
- 응답 형식은 `natural`, `business` 두 문자열 필드를 유지한다.
- Free Tier를 우선 사용하고, 모델별 요청·토큰 한도 및 데이터 처리 정책을 연동 전에 확인한다.
- 한국어 입력에 따른 토큰 사용량은 실제 테스트를 통해 확인한다. 무료 한도 내 사용을 목표로 하며 무료 이용 가능성을 보장하지 않는다.
- 한도 초과 시 오류를 안내하고, 공동 승인 없이 유료 모델이나 요금제로 자동 전환하지 않는다.

## 7. 향후 기능 Backlog (Future Feature Backlog)

다음 기능은 초기 MVP에 포함하지 않는다.

- 시간 기반 대화 맥락 유지
- 맥락 유지 시간 설정 및 Context On/Off
- 문법 교정 설명 및 어휘 설명
- 표현 변경 부분 하이라이트
- LocalStorage 기반 사용 기록
- Dark Mode
- 추가 표현 모드
- 고도화된 LLM 평가
- 추가 입력 언어, 다국어 출력 및 혼합 언어 입력의 공식 지원

두 개발자가 MVP를 실제 사용하고 개선 필요성을 확인한 뒤 공동 승인에 따라 도입한다.

## 8. 프로젝트 범위 제외 (Out of Scope)

- 상업적 사용 및 수익화
- 공개 서비스 배포
- 사용자 등록 및 인증
- 개인정보 수집
- 운영 환경 수준의 데이터베이스
- 모바일 앱 개발
- LLM 학습 및 Fine-tuning

## 9. 개발 로드맵 (Development Roadmap)

| 버전     | Milestone                | 주요 산출물                                              |
|----------|--------------------------|----------------------------------------------------------|
| Planning | Project Setup            | Charter, 저장소, 개발 합의                               |
| v0.1.0   | Static UI                | HTML, Bootstrap, Custom CSS                              |
| v0.2.0   | Interactive Prototype    | JavaScript, Mock Data, 결과 표시 상태, 입력 검증         |
| v0.3.0   | Backend Integration      | Flask, Mock API, Fetch 및 한글 데이터 전달 확인          |
| v1.0.0   | First Working MVP        | 실제 LLM 연동, 영어·한국어 입력, 두 영어 출력, 품질 검증 |
| Post-MVP | Usage and Review         | 실제 사용상의 한계 및 개선 요구사항                      |
| v1.1.0   | Potential Feature Update | 승인 시 시간 기반 Context                                |
| v1.x.x   | Iterative Improvements   | 실제 사용에 기반한 개선                                  |

Post-MVP 버전은 잠정적이며 공동 승인에 따른다. v0.2.0 및 v0.3.0의 Mock Data는 실제 번역 또는 재표현 결과가 아님을 명시한다.

## 10. 반복적 개발 전략 (Iterative Development Strategy)

1.  요구사항 또는 문제를 식별한다.
2.  해결 방안과 범위 변경을 논의한다.
3.  필요한 경우 GitHub Issue를 생성한다.
4.  Feature Branch를 생성한다.
5.  AI의 도움을 받아 개발한다.
6.  코드를 직접 이해하고 수정한다.
7.  기능을 테스트한다.
8.  서로의 변경사항을 리뷰한다.
9.  변경사항을 Commit하고 승인된 변경만 Merge한다.
10. 완료된 릴리스에 Tag를 생성하고 CHANGELOG를 업데이트한다.

모든 Commit이 새로운 릴리스 버전을 의미하지는 않는다. 주요 변경 및 복구 지점은 SVP Log에 기록하고, 실제 복구 가능한 Git Commit 등의 참조를 남긴다. Savepoint 생성 빈도는 팀 합의에 따른다.

## 11. 팀 협업 (Team Collaboration)

두 개발자는 Frontend 개발, Backend 연동, 테스트 및 문서화에 참여한다. 역할은 일시적으로 분담할 수 있으나 두 사람 모두 전체 애플리케이션의 주요 동작을 이해해야 한다.

Frontend는 직접 구현과 AI 지원을 병행한다. Backend의 AI 주도 구현 여부 및 Spec Kit 도입 여부는 별도로 논의하고 승인한다. CSS 및 JavaScript 실습 기회를 확보하기 위해 역할을 교대한다.

공유 Roadmap에서 다음 항목을 관리한다.

- 담당자, 개발 상태, 선행 작업 및 목표 버전
- Acceptance Criteria 및 Blocker
- Pull Request 또는 Commit 참조
- Decision Log: 주요 결정의 배경, 결과 및 근거
- SVP Log: 복구 지점과 관련 참조
- Test Cases 및 Release History

공유 원본 문서 변경, Main Branch Merge 및 Release는 팀 합의에 따라 수행한다.

## 12. 품질 관리 (Quality Management)

생성 결과는 다음 기준으로 평가한다.

| 평가 기준                          | 정의                                    |
|------------------------------------|-----------------------------------------|
| Semantic Fidelity                  | 원문의 의미 및 의도 보존                |
| Translation Accuracy               | 한국어 원문의 의미를 영어로 정확히 전달 |
| Grammatical Correctness            | 영어 문법의 정확성                      |
| Naturalness                        | 자연스러운 영어 표현                    |
| Tone Appropriateness               | 각 출력 모드에 적합한 표현              |
| Absence of Unsupported Information | 근거 없는 사실이나 맥락 추가 방지       |

원문의 이름, 숫자, 날짜, 약속, 부정 표현 및 불확실성을 보존한다. 한국어의 생략된 주어, 존댓말, 간접 전달, 모호한 지시어 및 추측 표현을 별도 테스트한다. 영어·한국어 각각의 정상 입력과 오류 입력을 검증하고 두 출력의 구조를 확인한다.

독립적인 LLM 요청이 할루시네이션을 제거한다고 가정하지 않는다. 예상 밖의 출력, 테스트 결과 및 알려진 한계를 문서화한다.

## 13. 보안·개인정보·법적 원칙 (Security, Privacy & Legal Principles)

- 적용되는 API 이용약관 및 사용 정책을 준수한다.
- Bootstrap 및 Bootswatch 등 실제 사용 리소스의 버전과 적용 라이선스를 확인하고 필요한 저작권·라이선스 고지를 유지한다.
- 추가 라이브러리 및 외부 자산의 조건을 별도로 검토한다.
- API Key 및 인증 정보를 공개하지 않는다. 서버 측 로컬 환경 변수로 관리하고 민감한 파일은 Git에서 제외한다.
- 개인정보, 민감정보 및 기밀정보를 테스트 입력으로 사용하지 않는다.
- MVP에서는 사용자 입력의 영구 저장을 구현하지 않는다.
- LLM 제공자의 데이터 보관 및 활용 정책을 검토한다. 애플리케이션의 대화 기록 미사용이 제공자의 데이터 미보관을 의미하지는 않는다.
- AI 생성 코드는 공개 전에 검토한다.
- 저장소 공개 전 두 개발자의 동의를 얻는다.

교육 목적이라고 해서 법적 의무나 라이선스 준수 의무가 면제되는 것은 아니다.

## 14. 완료 기준 (Definition of Done — v1.0.0)

- [ ] 영어 및 한국어 입력이 정상 처리되고 각각 두 가지 영어 출력이 생성된다.
- [ ] LLM API가 로컬 환경에서 정상 연동된다.
- [ ] 정상 제출당 단일 API 호출 및 구조화된 응답 처리가 확인된다.
- [ ] 입력 검증, Copy 및 Clear 기능이 정상 동작한다.
- [ ] 초기 결과 숨김, 성공 후 표시, Loading 및 오류 상태가 정상 동작한다.
- [ ] 반응형 디자인이 검증된다.
- [ ] 영어 재표현 및 한국어 번역 품질 테스트가 완료된다.
- [ ] API 사용 한도, 비용 및 데이터 정책이 검토된다.
- [ ] 두 개발자가 주요 애플리케이션 코드를 이해하고 직접 수정한 경험이 있다.
- [ ] GitHub 협업 및 상호 코드 리뷰가 완료된다.
- [ ] 인증 정보와 민감정보가 노출되지 않는다.
- [ ] 적용되는 제3자 이용약관 및 라이선스가 검토된다.
- [ ] README 및 CHANGELOG가 업데이트된다.
- [ ] 공동 승인 후 완성된 MVP에 v1.0.0 Tag를 생성한다.

## 15. 프로젝트 성공 기준 (Project Success Criteria)

1.  실제 동작하는 MVP 완성
2.  코딩 역량 향상
3.  Frontend–Backend 통신에 대한 이해
4.  LLM API 연동 및 출력 품질에 대한 이해
5.  성공적인 협업 개발
6.  책임 있는 AI 생성 코드 활용
7.  애플리케이션을 독립적으로 유지하고 개선할 수 있는 역량 확보

## 16. 프로젝트 철학 (Project Philosophy)

> Start small. Build with AI. Understand the code. Use it. Improve it. Learn with every version.

작게 시작하고, AI와 함께 만들고, 코드를 이해하고, 직접 사용하고, 개선하며, 매 버전마다 배운다.

------------------------------------------------------------------------

### 문서 개정 이력

| 문서 버전 | 주요 변경사항                                                                                                                   |
|-----------|---------------------------------------------------------------------------------------------------------------------------------|
| v2.0      | 초기 MVP 및 버전 기반 개발 전략 정의                                                                                            |
| v2.1      | 한글 문서 전환, 한국어 입력 MVP 반영, 단일 API 호출 및 Free Tier 우선 원칙, 결과 표시 UX, 번역 품질 기준 및 협업 기록 관리 반영 |

# MySkills

GitHub Copilot에서 재사용하기 위한 한국어 에이전트 및 스킬 모음.

## 에이전트 선택

| 에이전트 | 용도 |
|---|---|
| [ChatGPT-style Partner](.github/agents/chatgpt-style-partner.agent.md) | ChatGPT와 유사한 범용 대화·사고·설계·실행 경험을 목표로 하는 확장 프로필 |
| General Partner | 일상적인 기술 대화, 학습, 아이디어, 설계 및 구현을 함께 진행하는 기본 파트너 |
| Software Architect | 시스템 구조, 요구사항, 상태 전이, 인터페이스 설계 |
| Product Designer | 사용자 목적, 실제 사용 흐름, 업무 도구 및 제품 기획 |
| Design Reviewer | 독립적인 설계 검증, 누락 및 반례 탐색 |
| Implementation Engineer | 확정된 요구사항의 구현과 검증 |
| Debugging Engineer | 증거에 기반한 장애 분석과 원인 검증 |
| Knowledge Engineer | 도메인 지식 및 스킬의 구조화와 관리 |

## 사용법

1. `.github/agents/`의 필요한 `.agent.md` 파일을 작업 대상 리포지토리의 같은 경로에 복사한다.
2. Copilot 앱 또는 IDE에서 사용자 지정 에이전트를 선택한다. CLI를 사용할 경우 해당 환경의 에이전트 선택 기능을 사용한다.
3. 모델과 추론 강도는 환경에서 선택한다. 프로필에서는 특정 모델을 고정하지 않는다.

ChatGPT와 유사한 범용 경험을 원하면 ChatGPT-style Partner로 시작한다. 가벼운 범용 프로필은 General Partner를 사용한다. 복잡한 시스템은 Software Architect, 사용자 중심 제품은 Product Designer, 중요한 설계 검증은 Design Reviewer를 사용한다. 단순한 작업에는 여러 에이전트를 강제로 사용하지 않는다.

[ChatGPT-style Partner 사용 및 비교 평가](docs/chatgpt-style-partner.md)

## 운영 원칙

- 프롬프트와 설명은 한국어, 파일명은 영문으로 작성한다.
- 목적을 이해하되 명시 요구사항과 추론·가정을 구분한다.
- 필요하지 않은 변경 및 과잉 설계를 피한다.
- 도메인 지식은 프로젝트의 스킬이나 사양에서 확인하며 사실을 꾸며내지 않는다.
- 대화·설계 요청만으로 파일을 수정하거나 커밋하지 않는다.
- 도구 설정은 사용 환경에 맡긴다. 도구 접근 권한과 실제 작업 권한은 별개이며 에이전트 지침은 보안 경계가 아니다.
- 에이전트 간 전환은 사용자가 직접 수행할 수 있다. 자동 위임은 실행 환경에서 지원될 때만 활용한다.

공개 저장소이므로 회사 기밀, 인증 정보, 내부 사양은 추가하지 않는다.

## 참고

- [GitHub Copilot 사용자 지정 에이전트 구성](https://docs.github.com/en/copilot/reference/custom-agents-configuration)
- [IDE에서 사용자 지정 에이전트 사용](https://docs.github.com/en/copilot/how-tos/copilot-in-your-ide/use-copilot-agents/use-custom-agents)

## 이관한 Skill 라이브러리

원본: [dividend-calendar-app 고정 커밋](https://github.com/seokwangwoo/dividend-calendar-app/tree/2d48d1f28098a6e54ad450946304328cab28eb5f). 원본 파일은 삭제하지 않았으며 Skill 내용은 수정하지 않았다.

### Copilot 요구사항·사양서 키트 (9개)

[키트 사용 가이드](REQUIREMENTS-KIT.md) · [.github/skills/](.github/skills/)

| Skill | 용도 |
|---|---|
| requirements-analysis | 요구사항 분석 및 범위 합의 |
| requirements-review | 누락·과잉 설계 검토 |
| spec-writing | 간결하고 검증 가능한 사양 작성 |
| skill-authoring | Skill 작성·수정·리뷰 및 평가 |
| domain-discovery | 도메인 지식 구축 및 갱신 |
| equipment-overview | 장비 도메인 지도 |
| operation-mode | 운전 모드 지식 |
| communication | 통신 지식 |
| error-recovery | 오류 및 복구 지식 |

관련 참조, 검증 스크립트, [도메인 예제](docs/domain/), [템플릿](templates/), [분석 예시](examples/), [운영 가이드](docs/adoption.md)를 함께 제공한다. 장비 관련 지식은 가상 예시이므로 실제 프로젝트에 그대로 적용하지 않는다.

### Claude 개발 워크플로 Skill (10개)

[.claude/skills/](.claude/skills/)의 e2e-parallel, grill-me, issue-archiver, issue-implementer, issue-tdd, issue-writer, phase-executor, plan-designer, plan-executor, plan-to-e2e.

원래 경로와 내용을 유지했다. 일부 Skill에는 배당 앱의 디렉터리, 테스트 명령, 도구 및 워크플로 전제가 있으므로 다른 프로젝트에서 실행하기 전에 확인하고 조정한다. Copilot의 자동 인식 및 Claude 전용 도구 호환성은 별도 검증이 필요하다.

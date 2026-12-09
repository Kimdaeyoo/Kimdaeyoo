### 김대유, Unity 클라이언트 개발자 (9년차)

> 반복되는 콘텐츠 개발은 **구조로 줄이고**, 사람이 지키던 규칙은 **구조로 강제하는** Unity 클라이언트 개발자입니다.

- 솔리테어, 꾸미기, SLG, MMORPG, 방치형 등 다양한 장르의 프로젝트에서 콘텐츠 개발을 두루 맡아 왔습니다.
- 프로젝트마다 공통 로직을 UI 프레임워크, 확장 메서드, Context와 매니저 구조로 추상화해 재사용 가능한 클라이언트 아키텍처로 발전시켜 왔습니다.

**지금 하는 일**
- 클라이언트 프레임워크: Context 계층 + asmdef 강제 + 자체 DI 컨테이너
- 개인 Unity 패키지(UPM, 비공개) 정리: core, di, app, resource, data, ui 등
- 개인 프로젝트 BM(야구 매니저): AI를 활용한 개발
- AI 작업환경: 개인 LLM 위키(원격 MCP)와 역할 에이전트 파이프라인 — 설계, 결정, 검증은 직접, 구현은 Claude Code

---

#### 포트폴리오

| 저장소 | 내용 |
|---|---|
| [**unity-client-architecture**](https://github.com/Kimdaeyoo/unity-client-architecture) | Unity 클라이언트 포트폴리오: 아키텍처 v1(Context 계층, 엔티티, UI)과 v2(개인 패키지 발췌), 프로젝트 영상 |

#### 기술

**주로 쓰는 것** — Unity, C#, UniTask, R3, Addressables, MessagePack<br>
**협업** — Git 브랜치 전략, MR/PR 리뷰 문화, 코딩 규약 문서화, AI 협업 팀 규약(CLAUDE.md, rules)

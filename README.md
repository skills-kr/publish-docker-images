# Docker 이미지 게시하기

_GitHub Actions를 사용하여 Docker 이미지를 빌드하고 게시하는 방법을 배워보세요. 기본 명령어부터 전문 Docker 액션을 활용한 고급 자동화까지 단계별로 진행합니다._

## 환영합니다

- **대상**: Docker 이미지 생성 및 게시 자동화에 관심 있는 개발자와 DevOps 엔지니어
- **배울 내용**: 자동 버전 관리와 라이프사이클 관리를 포함한 GitHub Actions를 사용한 Docker 이미지 빌드 및 게시 방법
- **만들 것**: Docker 이미지를 자동으로 빌드하고 GitHub Container Registry에 게시하는 GitHub Actions 워크플로우
- **사전 요구사항**:
  - [GitHub Actions 시작하기](https://github.com/skills-kr/hello-github-actions) 실습 수준의 GitHub Actions 워크플로우 이해
  - 컨테이너화 및 [Docker](https://docs.docker.com/get-started/docker-overview/)에 대한 기본적인 이해

- **소요 시간**: 이 실습은 1시간 이내에 완료할 수 있습니다.

이 실습에서 다음을 수행합니다:

1. 개발 환경을 설정하고 GitHub Container Registry에 빌드 및 게시하는 기본 Docker 워크플로우 생성
1. 성능 향상을 위한 전문 Docker 액션으로 워크플로우 강화
1. Git 컨텍스트 기반 자동 버전 관리를 위한 동적 태깅 구현
1. 기능 생성, 풀 리퀘스트, 릴리스를 통한 완전한 개발 라이프사이클 실습

### 이 실습을 시작하는 방법

실습을 내 계정으로 복사한 뒤, Octocat(Mona)이 첫 번째 레슨을 준비할 때까지 **약 20초** 기다린 후 **페이지를 새로고침**하세요.

[![](https://img.shields.io/badge/실습%20복사-%E2%86%92-1f883d?style=for-the-badge&logo=github&labelColor=197935)](https://github.com/new?template_owner=skills-kr&template_name=publish-docker-images&owner=%40me&name=skills-publish-docker-images&description=실습:+Docker+이미지+게시하기&visibility=public)

<details>
<summary>문제가 있나요? 🤷</summary><br/>

실습을 복사할 때 다음 설정을 권장합니다:

- 소유자(owner)는 개인 계정 또는 조직(organization)을 선택하세요.

- 비공개 저장소는 Actions 사용 시간이 소모되므로 공개 저장소를 만드는 것을 권장합니다.

20초 후에도 실습이 준비되지 않으면 [Actions](../../actions) 탭을 확인하세요.

- 작업이 실행 중인지 확인하세요. 때로는 조금 더 오래 걸릴 수 있습니다.

- 실패한 작업이 표시되면 이슈를 제출해 주세요. 버그를 발견하셨네요! 🐛

</details>

---

> **참고**: 이 실습은 [skills/publish-docker-images](https://github.com/skills/publish-docker-images)를 기반으로 한글화하고, [🏆 GitHub Skills Workshop Dashboard](https://github-skills.studydev.com)와 연계되어 있습니다.

&copy; 2026 GitHub &bull; [Code of Conduct](https://www.contributor-covenant.org/version/2/1/code_of_conduct/code_of_conduct.md) &bull; [MIT License](https://gh.io/mit)

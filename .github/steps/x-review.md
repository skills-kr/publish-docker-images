## 리뷰

_축하합니다! 이 실습을 완료하고 GitHub Container Registry에 패키지를 게시하는 방법을 배우셨습니다!_

<img src="https://octodex.github.com/images/repo.png" alt="축하" width=200 align=right>

여러분이 달성한 내용을 정리해 봅시다:

- `GITHUB_TOKEN`을 사용하여 적절한 인증과 권한으로 **GitHub Packages 통합을 설정**했습니다
- GitHub Container Registry (`ghcr.io`)에 컨테이너 이미지를 빌드하고 게시하는 **Docker 게시 워크플로우를 생성**했습니다
- `docker/login-action`, `docker/build-push-action`, `docker/setup-buildx-action`을 포함한 공식 Docker 액션으로 **워크플로우를 강화**했습니다
- `docker/metadata-action`으로 Git 컨텍스트(브랜치, Pull Request, 릴리스)에 따라 적절한 태그를 자동으로 생성하는 **동적 태깅을 구현**했습니다
- 기능 생성, Pull Request, 릴리스를 통한 적절한 컨테이너 버전 관리로 **완전한 개발 라이프사이클을 실습**했습니다

### 다음 단계

- 다른 [GitHub Skills 실습](https://learn.github.com/skills)을 확인해 보세요.
  - [Actions로 테스트하기](https://github.com/skills-kr/test-with-actions) 실습을 통해 GitHub Actions로 테스트를 자동화하는 방법을 배워보세요! 패키지를 게시하기 전에 자동화된 테스트를 실행하는 것은 좋은 습관입니다!
- [GitHub Packages](https://docs.github.com/en/packages) 및 [GitHub Container Registry](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry)에 대한 자세한 내용은 GitHub Docs를 참조하세요.

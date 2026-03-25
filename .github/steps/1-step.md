## Step 1: GitHub Packages 첫 번째 상호작용

여러분과 팀은 **Stackoverflown**이라는 멋진 웹 기반 게임을 열심히 만들어 왔습니다. 큰 인기를 끌고 있어서, 이제 이 게임을 **패키징하고 버전 관리**하여 어디서든 쉽게 실행하고 서버에 배포할 수 있도록 배포하려 합니다.

<img alt="Stackoverflown 게임 스크린샷" src="https://github.com/user-attachments/assets/8eb5fa0c-9282-459e-9d15-320c13f74263" width="900">

이를 효율적으로 수행하기 위해, GitHub Actions를 사용하여 앱의 새 버전을 패키징하는 과정을 자동화해 봅시다!

### 📖 이론: GitHub Packages와 Container Registry에 대해

GitHub Packages는 컨테이너와 기타 의존성을 포함한 패키지를 호스팅하고 관리하는 플랫폼입니다. 일반적으로 사용되는 패키지 관리자를 위한 다양한 패키지 레지스트리를 제공합니다:

- 🐳 **Docker**
- 📦 npm
- 💎 RubyGems
- 🪶 Apache Maven
- 🐘 Gradle
- 🔷 NuGet

GitHub Packages는 저장소에만 연결되는 것이 아니라 GitHub 계정(사용자 또는 조직) 네임스페이스에 연결됩니다. 이는 여러 저장소에서 패키지를 배포하고 재사용하고 싶을 때 유용합니다.

이 실습에서는 🐳 **[Docker](https://docs.docker.com/get-started/docker-overview/)** 이미지를 **[GitHub Container Registry](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry)** (`ghcr.io`)에 게시하는 자동화를 설정합니다. GitHub Actions 내장 `GITHUB_TOKEN` 시크릿으로 레지스트리 인증이 가능하도록 `packages` `permission`을 설정해야 합니다.


> [!NOTE]
> GitHub Packages는 공개 저장소에서 무료입니다.
>
> 비공개 저장소의 경우 매월 일정량의 무료 스토리지와 데이터 전송이 제공됩니다. 자세한 내용은 [GitHub Packages 요금 정보](https://docs.github.com/en/billing/concepts/product-billing/github-packages)를 확인하세요.

### ⌨️ 활동: 개발 환경 설정하기

**GitHub Codespaces**를 사용하여 클라우드 기반 개발 환경을 설정하고 나머지 실습을 진행합시다!

1. 아래 버튼을 우클릭하여 새 탭에서 **Create Codespace** 페이지를 여세요. 기본 설정을 사용합니다.

   [![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/{{full_repo_name}}?quickstart=1)

1. **Repository** 필드가 원본이 아닌 여러분의 실습 사본인지 확인한 후, 초록색 **Create Codespace** 버튼을 클릭하세요.

   - ✅ 여러분의 사본: `/{{full_repo_name}}`
   - ❌ 원본: `/skills/publish-docker-images`

1. Visual Studio Code가 브라우저에서 완전히 로드될 때까지 잠시 기다리세요.

### ⌨️ 활동: 기본 Docker 게시 워크플로우 생성하기

**Stackoverflown** 게임을 Docker 이미지로 빌드하고 게시하는 워크플로우를 만들어 봅시다.

1. Codespace에서 `.github/workflows` 디렉토리 안에 다음 이름의 새 워크플로우 파일을 생성하세요:

   ```text
   docker-publish.yml
   ```

1. 해당 파일에 워크플로우 이름, 이벤트 트리거, 권한을 정의합니다:

   ```yaml
   name: Docker Publish

   on:
     push:
       branches:
         - main

   permissions:
     contents: read
     packages: write
   ```

   이 워크플로우는 `main` 브랜치로 푸시된 모든 커밋에서 실행되며, 저장소 내용을 읽고 GitHub Container Registry에 패키지를 푸시할 수 있는 권한을 가집니다.

1. 파일 끝에 `build-and-push` 작업을 추가합니다:

   ```yaml
   jobs:
     build-and-push:
       runs-on: ubuntu-latest
       steps:
         - uses: actions/checkout@v6
         - name: Log in to the Container registry
           uses: docker/login-action@v3
           with:
             registry: ghcr.io
             username: {% raw %}${{ github.actor }}{% endraw %}
             password: {% raw %}${{ secrets.GITHUB_TOKEN }}{% endraw %}
         - name: Build and push Docker image
           run: |
             docker build . --tag ghcr.io/{{ full_repo_name | lower }}/stackoverflown:main
             docker push ghcr.io/{{ full_repo_name | lower }}/stackoverflown:main
   ```

   이 작업은 저장소 코드를 체크아웃하고, `GITHUB_TOKEN`을 사용하여 GitHub Container Registry에 인증한 후, Docker 이미지를 빌드하고 GitHub 계정 아래 레지스트리에 게시합니다.

   > 🪧 참고: `docker build`는 저장소에 있는 🐳 **Dockerfile** 파일의 지시 사항에 따라 애플리케이션을 패키징합니다

1. 변경 사항을 `main` 브랜치에 커밋하고 푸시하세요.
1. 변경 사항을 푸시하면 방금 만든 워크플로우가 처음으로 실행됩니다. [**Actions**](https://github.com/{{ full_repo_name }}/actions) 탭에서 모니터링하고 **성공적으로 완료**되는지 확인하세요.

<details>
<summary>문제가 있나요? 🤷</summary><br/>

워크플로우가 실패하면 **Actions** 탭에서 오류 로그를 확인하세요. 일반적인 문제는 다음과 같습니다:

- YAML의 잘못된 들여쓰기. 터미널에서 `actionlint` 명령을 실행하여 오류가 있는지 확인해 보세요.
- 이미지 이름의 대문자 (Docker는 소문자를 필요로 합니다)

</details>

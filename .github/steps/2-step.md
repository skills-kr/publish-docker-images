## Step 2: Docker Actions로 레벨 업

잘하셨습니다!

방금 한 커밋이 워크플로우의 첫 번째 실행을 트리거하고 Docker 이미지를 여러분의 계정 아래 GitHub Container Registry에 게시했을 것입니다.

해당 이미지를 다운로드하는 방법과 오픈소스 Docker 액션으로 워크플로우를 강화하는 방법을 알아봅시다.

### 📖 이론: 전문 Docker Actions

방금 사용한 `docker/login-action`과 마찬가지로, 컨테이너 워크플로우에 상당한 개선을 제공하는 다른 오픈소스 액션들도 있습니다. 몇 가지를 살펴봅시다:

| 액션                          | 장점                                                                                                               |
| :--------------------------- | :---------------------------------------------------------------------------------------------------------------- |
| `docker/build-push-action`   | 멀티 플랫폼 빌드, 시크릿, 원격 캐시 및 고급 빌드 기능 지원                                                            |
| `docker/setup-qemu-action`   | 다른 아키텍처(예: ARM64)용 빌드 지원                                                                                 |
| `docker/setup-buildx-action` | 멀티 플랫폼 빌드, 캐시 내보내기 및 전체 [BuildKit](https://docs.docker.com/build/buildkit/) 지원                      |

> [!TIP]
> 이러한 액션들은 다른 많은 액션과 마찬가지로 [GitHub Marketplace](https://github.com/marketplace?query=docker&type=actions)에서 사용할 수 있습니다.

### ⌨️ (선택) 활동: Docker 이미지 풀 및 실행하기

이전 단계의 커밋이 워크플로우의 첫 번째 실행을 트리거하고 Docker 이미지를 GitHub Container Registry에 게시했을 것입니다.

해당 이미지를 풀(pull)하고 Codespace에서 실행하여 게임이 동작하는 모습을 확인해 봅시다!

1. 저장소 [메인 페이지](https://github.com/{{ full_repo_name }})로 이동하세요
1. 오른쪽의 **Packages** 섹션에서 `{{ repo_name | lower }}/stackoverflown`을 클릭하세요

   <img width="300" alt="패키지 버튼을 보여주는 이미지" src="https://github.com/user-attachments/assets/ada36c5a-f1ce-4125-9008-661976ffaa15" />


1. `docker pull ...`로 시작하는 명령을 복사하세요
1. Codespace로 돌아가서 터미널에서 해당 명령을 실행하여 컨테이너 레지스트리에서 이미지를 다운로드하세요
1. 이미지가 로컬에서 사용 가능한지 다음 명령으로 확인하세요:

   ```bash
   docker images
   ```

1. 해당 이미지에서 Docker 컨테이너를 생성하고 Stackoverflown 앱이 실행되는 모습을 확인합시다!

   ```bash
   docker run -p 8080:80 ghcr.io/{{ full_repo_name | lower }}/stackoverflown:main
   ```

1. `Ports` 탭에서 포트 `8080`을 통해 애플리케이션에 접근할 수 있습니다

   <img width="600" alt="포트 탭을 보여주는 이미지" src="https://github.com/user-attachments/assets/80944d79-898a-43f9-94a0-6a9cc153f38d" />


   > ✨ 잠시 게임을 즐겨보세요!

1. 터미널에서 `Ctrl + C`를 눌러 애플리케이션 실행을 중지할 수 있습니다

> [!NOTE]
> 이 실습 전반에 걸쳐 이미지의 다양한 버전을 게시하게 됩니다. 명시적으로 지시되지 않더라도 이와 동일한 단계를 사용하여 생성한 모든 버전을 풀하고 실행할 수 있습니다.

### ⌨️ 활동: 오픈소스 Docker Actions 활용하기

더 견고하고 기능이 풍부한 빌드 프로세스를 위해 공식 Docker 액션을 사용하도록 워크플로우를 편집합시다.

1. `.github/workflows/docker-publish.yml` 파일을 여세요.
1. 기존의 `docker` 명령어가 있는 `Build and push Docker image` 단계를 제거하세요. 오픈소스 액션으로 대체할 것입니다.

    > ❗ **주의:** `Build and push Docker image` 단계만 제거하세요. `actions/checkout`과 `docker/login-action` 액션이 있는 단계는 **제거하지 마세요**.

   이제 방금 제거한 `Build and push Docker image` 단계 자리에 다음 세 단계를 추가하세요.

   이 단계들은 멀티 아키텍처 빌드를 위한 QEMU 설정, Docker Buildx 설정, 그리고 두 개의 다른 태그로 Docker 이미지를 빌드하고 푸시합니다.

   ```yaml
   - name: Set up QEMU
     uses: docker/setup-qemu-action@v3
   - name: Set up Docker Buildx
     uses: docker/setup-buildx-action@v3
   - name: Build and push Docker image
     uses: docker/build-push-action@v6
     with:
       context: .
       push: true
       platforms: linux/amd64,linux/arm64
       tags: |
         ghcr.io/{{ full_repo_name | lower }}/stackoverflown:main
         ghcr.io/{{ full_repo_name | lower }}/stackoverflown:{% raw %}${{ github.sha }}{% endraw %}
   ```

   YAML 들여쓰기가 올바르게 설정되었는지 확인하세요!

   > 💡 **팁:** 터미널에서 `actionlint` 명령을 실행하여 워크플로우가 올바르게 포맷되었는지 확인할 수 있습니다.

   <details>
   <summary>문제가 있나요? 🤷 전체 워크플로우 파일 보기</summary><br/>

   필요한 경우, 업데이트된 워크플로우 파일의 전체 내용은 다음과 같습니다:

    ```yaml
    name: Docker Publish

    on:
      push:
        branches:
          - main

    permissions:
      contents: read
      packages: write
      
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
          - name: Set up QEMU
            uses: docker/setup-qemu-action@v3
          - name: Set up Docker Buildx
            uses: docker/setup-buildx-action@v3
          - name: Build and push Docker image
            uses: docker/build-push-action@v6
            with:
              context: .
              push: true
              platforms: linux/amd64,linux/arm64
              tags: |
                ghcr.io/{{ full_repo_name | lower }}/stackoverflown:main
                ghcr.io/{{ full_repo_name | lower }}/stackoverflown:{% raw %}${{ github.sha }}{% endraw %}
    ```

   </details>

1. 변경 사항을 `main` 브랜치에 커밋하고 푸시하세요. 변경 사항을 푸시하면 Mona가 작업을 확인하고 다음 단계를 준비합니다!
1. 저장소의 [Actions](https://github.com/{{ full_repo_name }}/actions) 탭에서 워크플로우 실행을 모니터링하고 **성공적으로 완료**되는지 확인하세요.

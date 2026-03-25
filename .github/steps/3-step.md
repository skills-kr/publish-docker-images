## Step 3: 메타데이터를 활용한 동적 태깅

잘하셨습니다! 이제 공식 Docker 액션을 사용하여 멀티 플랫폼용 이미지를 빌드하고 푸시하는 워크플로우가 완성되었습니다.

이제 다양한 이벤트 트리거에 따라 자동으로 다른 이미지 태그를 생성하도록 워크플로우를 더 스마트하게 만들어 봅시다.

### 📖 이론: 라이프사이클 기반 게시

실제 소프트웨어 개발 라이프사이클(SDLC)에서는 main 브랜치에 푸시할 때뿐만 아니라 다양한 단계에서 Docker 이미지를 게시해야 하는 경우가 많습니다.

이러한 다양한 이벤트에 대해 서로 다른 태깅 전략을 선택할 수 있으며, 일반적인 시나리오의 예시는 다음과 같습니다:

- **새 커밋**:
  - 브랜치 이름을 사용하는 변경 가능한 태그 (예: `main`).
  - 커밋 SHA를 사용하는 고유 태그 (예: `28270383c5854bf`).
- **Pull Request 업데이트**: 테스트를 위한 빌드 및 게시 (예: `pr-123`).
- **버전 릴리스**: Git 태그로 트리거되는 안정 버전 (예: `v1.0.0`, `latest`).

워크플로우 파일에서 이 모든 태깅 전략을 수동으로 관리하면 복잡해질 수 있습니다. `docker/metadata-action`은 워크플로우를 트리거한 Git 컨텍스트(브랜치, 태그 또는 PR)에 따라 Docker 태그를 자동으로 생성하여 이를 단순화합니다.

| 이벤트             | Ref                        | 태그                       |
| :---------------- | :------------------------- | :------------------------- |
| Pull Request      | `refs/pull/2/merge`        | `pr-2`                     |
| 브랜치 푸시        | `refs/heads/main`          | `main`                     |
| 태그 푸시          | `refs/tags/v1.2.3`         | `v1.2.3`, `latest`         |
| 태그 푸시          | `refs/tags/v2.0.8-beta.67` | `v2.0.8-beta.67`, `latest` |
| workflow_dispatch | `refs/heads/main`          | `main`                     |

### ⌨️ 활동: 추가 트리거 및 메타데이터 액션 추가하기

여러 트리거를 지원하고 동적 Docker 이미지 태깅을 위한 메타데이터 액션을 사용하도록 워크플로우를 업데이트합시다.

1. `.github/workflows/docker-publish.yml` 파일을 편집하세요.
1. 워크플로우의 이벤트 트리거 부분을 다음의 모든 트리거를 포함하도록 업데이트하세요

   ```yaml
   on:
     push:
       branches:
         - main
       tags:
         - "v*"
     pull_request:
       branches:
         - main
     workflow_dispatch:
   ```

1. Docker 이미지의 메타데이터를 추출하는 단계를 추가하세요

    ❗️ `docker/build-push-action` 단계 **앞에** 배치하세요.

    ```yaml
    - name: Extract metadata for Docker
      id: meta
      uses: docker/metadata-action@v5
      with:
        images: ghcr.io/{{ full_repo_name | lower }}/stackoverflown
    ```

1. 생성된 태그를 사용하도록 `docker/build-push-action` 단계를 업데이트하세요.

   ```yaml
   - name: Build and push Docker image
     uses: docker/build-push-action@v5
     with:
       context: .
       push: true
       platforms: linux/amd64,linux/arm64
       tags: {% raw %}${{ steps.meta.outputs.tags }}{% endraw %}
   ```

    YAML 들여쓰기가 올바르게 설정되었는지 확인하세요!

    > 💡 **팁:** 터미널에서 `actionlint` 명령을 실행하여 워크플로우가 올바르게 포맷되었는지 확인할 수 있습니다.

1. 변경 사항을 `main` 브랜치에 커밋하고 푸시하세요.
1. 변경 사항을 커밋하면 Mona가 다음 단계를 준비합니다!

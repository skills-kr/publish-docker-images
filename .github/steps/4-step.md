## Step 4: 게임 릴리스하기

Git 컨텍스트에 따라 Docker 이미지에 자동으로 태그를 지정하는 견고한 워크플로우를 성공적으로 설정했습니다!

이제 실제 개발 사이클을 시뮬레이션하여 테스트해 봅시다: 기능 추가, 병합, 새 버전 릴리스.

### ⌨️ 활동: 기능 추가하기

소스 코드에 간단한 코드 변경을 추가하는 것으로 시작합시다.

1. `feature/add-high-score`라는 새 브랜치로 전환합니다:

   ```bash
   git branch feature/add-high-score
   git checkout feature/add-high-score
   ```

1. `src/index.html` 파일을 여세요.
1. `20번째 줄`에서 점수에 대한 `info-section` 영역을 아래 예시로 교체하세요.

   ```txt
   <div class="info-section">
      <h3>Current Score</h3>
      <div class="score" id="score">0</div>
      <h3>High Score</h3>
      <div class="high-score" id="high-score">0</div>
   </div>
   ```

   이것은 3가지 종류의 변경을 보여줍니다:

   - `Score` 라벨을 `Current Score`로 수정
   - `High Score` 정보 추가
   - `status` 정보 제거

1. 변경 사항을 `feature/add-high-score` 브랜치에 커밋하고 푸시하세요.

   ```bash
   git add src/index.html
   git commit -m "Add high score display"
   git push -u origin feature/add-high-score
   ```

### ⌨️ 활동: Pull Request 생성하기

기능 브랜치가 준비되었으니, Pull Request를 만들어 워크플로우가 적절한 `pr-X` 태그로 이미지를 빌드하는지 확인합시다.

1. 새 브라우저 탭에서 저장소의 [Pull Requests](https://github.com/{{full_repo_name}}/pulls) 탭으로 이동하세요.
1. 방금 만든 브랜치에서 `main` 브랜치를 대상으로 Pull Request를 생성하세요.
   > ⏳ **기다리세요:** 아직 병합하지 마세요!
1. **[Actions](https://github.com/{{full_repo_name}}/actions)** 탭으로 이동하여 Pull Request에 의해 트리거된 `Docker Publish` 워크플로우 실행을 확인하세요.
   - 이 실행은 `pr-X` 태그(예: `pr-2`)로 이미지를 빌드합니다.
1. 워크플로우가 성공적으로 완료되면 저장소의 **Packages** 섹션에서 이미지가 있는지 확인하세요.
1. (선택) Codespace에서 이미지를 풀하고 실행하여 병합 전에 변경 사항을 확인할 수 있습니다!

   `<PR_NUMBER>`를 실제 Pull Request 번호로 교체하세요:

   ```bash
   docker run -d -p 8080:80 ghcr.io/{{ full_repo_name | lower }}/stackoverflown:pr-<PR_NUMBER>
   ```

   `Ports` 탭에서 포트 `8080`을 통해 애플리케이션에 접근하여 새로운 최고 점수 기능을 확인할 수 있습니다!

   <img width="600" alt="포트 탭을 보여주는 이미지" src="https://github.com/user-attachments/assets/80944d79-898a-43f9-94a0-6a9cc153f38d" />

### ⌨️ 활동: Pull Request 병합 및 릴리스 생성하기

좋습니다! 이제 Pull Request를 병합하고 적절한 버전 태그로 안정 릴리스를 생성합시다.

1. Pull Request로 돌아가서 `main`에 병합하세요.
   > 🪧 **참고:** 이것은 새로운 **Docker Publish** 워크플로우 실행도 트리거합니다
1. 저장소의 **Code** 탭으로 이동하여 **Releases** (오른쪽 사이드바)를 클릭하세요.

   <img width="300" alt="저장소의 릴리스 섹션을 보여주는 이미지" src="https://github.com/user-attachments/assets/a132ef5f-43cb-490c-b1fc-119f40eedb7c" />

1. 새 릴리스를 생성하세요:
   - Choose a tag: `v1.0.0` (새 태그 생성)
   - Target: `main`
   - Release Title: `v1.0.0`
   - Release notes: `First official release with high score tracking!`

   <details>
   <summary>📸 스크린샷 보기</summary><br/>


   <img width="600" alt="릴리스 생성 페이지 스크린샷" src="https://github.com/user-attachments/assets/c7e275b7-6881-41e0-a0d6-e59194f0c335" />
   
   </details>

1. 하단에서 **Publish release** 버튼을 클릭하세요.
1. **[Actions](https://github.com/{{full_repo_name}}/actions)** 탭으로 마지막으로 이동하세요. 새 태그에 의해 트리거된 워크플로우 실행을 볼 수 있을 것입니다.
   - 이 실행은 `v1.0.0` 태그로 이미지를 빌드합니다.
1. 워크플로우가 성공적으로 완료되면 저장소의 **Packages** 섹션에서 `v1.0.0` 이미지가 있는지 확인하세요.
1. 릴리스가 게시되면 Mona가 간단한 실습 리뷰를 제공합니다!

### ⌨️ 활동: (선택) 패키지 설정 관리하기

완료되었습니다! 선택 단계로, Docker 이미지의 패키지 설정을 탐색하여 가시성, 접근 제어를 조정하거나 원하는 경우 패키지를 삭제할 수 있습니다.

<details>
<summary>✨ 보너스 단계: 패키지 설정 관리</summary>

1. **Stackoverflown** 패키지 페이지로 이동하여 오른쪽의 **Package settings**를 클릭하세요.
   
   <img width="600"  alt="패키지 설정 버튼을 보여주는 이미지" src="https://github.com/user-attachments/assets/0c3c531b-5337-4d02-a364-b0ff28abb582" />


1. (선택) **Manage Actions access** 아래에서 현재 저장소 외에 이 패키지에 접근할 수 있는 추가 저장소를 선택할 수 있습니다.

   <img width="600" alt="Actions 접근 관리를 보여주는 이미지" src="https://github.com/user-attachments/assets/ed15d318-2b44-4120-9c83-a5d01afdadd2" />

   > 💡 **팁:** 이것은 여러 저장소가 동일한 패키지에 접근해야 하는 조직 설정에서 특히 유용합니다.

1. (선택) **Danger Zone** 아래에서 가시성을 변경하거나 패키지(의 모든 버전)를 삭제할 수 있습니다.

   <img width="600" alt="Danger Zone 섹션을 보여주는 이미지" src="https://github.com/user-attachments/assets/7928c7c0-def3-4d51-9a1d-42273ff68a36" />

   > ❕ **중요:** 패키지는 저장소가 아닌 **계정**에 연결되어 있으므로, 이 저장소를 삭제해도 패키지는 **삭제되지 않습니다**. 패키지를 삭제하려면 이 페이지에서 직접 삭제해야 합니다.

</details>

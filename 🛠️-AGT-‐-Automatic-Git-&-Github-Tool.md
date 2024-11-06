AGT(Automatic Git & Github Tool)는 GitHub Issue 기반의 브랜치 관리와 PR 생성을 자동화하는 도구입니다.

## 📋 목차
- [사전 준비사항](#사전-준비사항)
- [설치 방법](#설치-방법)
  - [MacOS](#-macos)
  - [Windows](#-windows)
- [명령어](#명령어)
- [동작 예시](#동작-예시)
- [문제 해결](#문제-해결)

## 사전 준비사항
- Git이 설치되어 있어야 합니다
- GitHub 계정이 필요합니다
- 프로젝트에 dev-fe와 dev-be 브랜치가 존재해야 합니다
- `.github/CODEOWNERS` 파일이 설정되어 있어야 합니다
- `.github/pull_request_template.md` 파일이 설정되어 있어야 합니다

## 설치 방법

### 🍎 MacOS

1. **GitHub CLI 설치**
   ```bash
   # Homebrew를 통한 설치
   brew install gh
   ```

2. **GitHub 계정 연동**
   ```bash
   gh auth login
   ```
   - 프롬프트에 따라 진행:
     1. `? What account do you want to log into?` → `GitHub.com` 선택
     2. `? What is your preferred protocol for Git operations?` → `HTTPS` 선택
     3. `? Authenticate Git with your GitHub credentials?` → `Yes` 선택
     4. `? How would you like to authenticate GitHub CLI?` → `Login with a web browser` 선택
     5. 표시된 one-time code를 복사
     6. 자동으로 열리는 브라우저에서 GitHub 로그인
     7. 복사한 코드 입력하여 인증 완료

3. **AGT 스크립트 설치**
   ```bash
   # AGT 스크립트를 위한 디렉터리 생성
   mkdir -p ~/agt-tool
   
   # 스크립트 다운로드 및 설치
   curl -o ~/agt-tool/agt.sh https://raw.githubusercontent.com/boostcampwm-2024/web19-Clovapatra/refs/heads/main/.agt/agt.sh
   chmod +x ~/agt-tool/agt.sh
   ```

4. **환경변수 설정**
   ```bash
   # .zshrc 파일에 다음 내용 추가
   echo 'export PATH="$PATH:$HOME/agt-tool"' >> ~/.zshrc
   echo 'alias agt="agt.sh"' >> ~/.zshrc
   
   # 설정 적용
   source ~/.zshrc
   ```

### 🪟 Windows

1. **GitHub CLI 설치**
   
   a. 웹 브라우저에서 https://cli.github.com 접속
   
   b. "Download for Windows" 버튼 클릭
   
   c. 다운로드된 설치 파일(gh_x.x.x_windows_amd64.msi) 실행
   
   d. 설치 마법사의 안내에 따라 진행:
      - "Next" 클릭
      - 설치 경로 확인 후 "Next" 클릭
      - "Install" 클릭
      - 설치 완료 후 "Finish" 클릭

2. **GitHub 계정 연동**
   
   a. PowerShell 또는 명령 프롬프트를 관리자 권한으로 실행
   
   b. 다음 명령어 실행:
   ```powershell
   gh auth login
   ```
   
   c. 프롬프트에 따라 진행:
      1. `? What account do you want to log into?` → `GitHub.com` 선택 (방향키로 이동 후 Enter)
      2. `? What is your preferred protocol for Git operations?` → `HTTPS` 선택
      3. `? Authenticate Git with your GitHub credentials?` → `Yes` 선택
      4. `? How would you like to authenticate GitHub CLI?` → `Login with a web browser` 선택
      5. 표시된 one-time code를 복사
      6. 자동으로 열리는 브라우저에서 GitHub 로그인
      7. 복사한 코드를 입력하여 인증 완료

3. **AGT 스크립트 설치**
   
   a. PowerShell을 관리자 권한으로 실행
   
   b. 다음 명령어들을 순서대로 실행:
   ```powershell
   # AGT 스크립트를 위한 디렉터리 생성
   mkdir "$env:USERPROFILE\agt-tool"
   
   # 스크립트 다운로드
   Invoke-WebRequest -Uri "https://raw.githubusercontent.com/boostcampwm-2024/web19-Clovapatra/refs/heads/main/.agt/agt.ps1" -OutFile "$env:USERPROFILE\agt-tool\agt.ps1"
   
   # agt.cmd 파일 생성 (PowerShell 스크립트를 cmd 명령어로 실행하기 위한 래퍼)
   @"
   @echo off
   powershell -ExecutionPolicy RemoteSigned -File "%USERPROFILE%\agt-tool\agt.ps1" %*
   "@ | Out-File -FilePath "$env:USERPROFILE\agt-tool\agt.cmd" -Encoding ascii

4. **환경변수 설정**
   
   a. 시스템 환경 변수 편집창 열기:
      - Windows 키 + R 을 눌러 실행 창 열기
      - "sysdm.cpl" 입력 후 확인
      - "고급" 탭 선택
      - "환경 변수" 버튼 클릭
   
   b. Path 환경변수 편집:
      - "사용자 변수" 섹션에서 "Path" 선택
      - "편집" 버튼 클릭
      - "새로 만들기" 버튼 클릭
      - `%USERPROFILE%\agt-tool` 입력
      - "확인" 버튼 클릭하여 모든 창 닫기
   
   c. PowerShell 실행 정책 설정:
   ```powershell
   Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
   ```
5. **설치 확인**

   a. 새로운 터미널 창을 열고 다음 명령어로 AGT가 정상적으로 설치되었는지 확인:
   ```powershell
   agt --help
   ```

## 명령어

### 🔍 `agt list`
현재 저장소의 모든 이슈를 번호 순으로 정렬하여 보여줍니다.
```bash
$ agt list
=== Open Issues ===
#2   [BE] 새로운 게임방을 생성한다.
#4   [BE] 개설된 게임방의 목록을 가져온다.
#8   [FE] 게임방 컴포넌트 생성
#9   [BE] 닉네임을 설정한다
```

### 🌿 `agt branch`
이슈 번호를 입력받아 해당 이슈의 제목을 기반으로 새로운 브랜치를 생성합니다.
- 브랜치 명명 규칙: `feature-{fe/be}-#{issue-number}`
- 소스 브랜치: 
  - FE 이슈: `dev-fe`
  - BE 이슈: `dev-be`

```bash
$ agt branch
=== Open Issues ===
#2   [BE] 새로운 게임방을 생성한다.
#4   [BE] 개설된 게임방의 목록을 가져온다.
#8   [FE] 게임방 컴포넌트 생성
#9   [BE] 닉네임을 설정한다
Select issue number: 2
Creating and switching to branch: feature-be-#2 from dev-be
Successfully created and switched to branch: feature-be-#2
```

### 🔀 `agt pr`
현재 feature 브랜치에서 PR을 자동으로 생성합니다.
- PR 제목은 이슈 제목과 동일하게 설정됩니다.
- Reviewer는 CODEOWNERS 파일에서 본인을 제외한 모든 사람으로 설정됩니다.
- Assignees는 본인으로 설정됩니다.
- PR 템플릿이 자동으로 적용되며 이슈 번호가 자동 입력됩니다.

```bash
$ agt pr
Creating PR with title: [BE] 새로운 게임방을 생성한다.
Base branch: dev-be
Reviewers: @reviewer1,@reviewer2
Successfully created PR for issue #2
```

## 문제 해결

### ❌ 일반적인 오류

1. **Git 저장소가 아닌 경우**
   ```
   Error: Not a git repository. Please run 'git init' first.
   ```
   ➡️ 해결: `git init` 명령어로 Git 저장소 초기화

2. **GitHub CLI 인증 오류**
   ```
   Error: Please run 'gh auth login' to authenticate with GitHub.
   ```
   ➡️ 해결: `gh auth login` 실행하여 재인증

3. **잘못된 이슈 제목 형식**
   ```
   Error: Issue title must start with [FE] or [BE]
   ```
   ➡️ 해결: 이슈 제목 형식을 `[FE]` 또는 `[BE]`로 시작하도록 수정

4. **소스 브랜치가 없는 경우**
   ```
   Error: Source branch 'dev-fe' does not exist
   ```
   ➡️ 해결: 해당하는 dev-fe 또는 dev-be 브랜치가 존재하는지 확인

5. **feature 브랜치가 아닌 곳에서 PR 생성 시도**
   ```
   Error: Current branch is not a feature branch
   ```
   ➡️ 해결: feature-fe-#번호 또는 feature-be-#번호 형식의 브랜치에서만 PR 생성 가능

### 🔄 권한 문제 해결

#### MacOS
```bash
# 스크립트 실행 권한 부여
chmod +x ~/agt-tool/agt.sh
```

#### Windows
```powershell
# PowerShell 실행 정책 변경
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```
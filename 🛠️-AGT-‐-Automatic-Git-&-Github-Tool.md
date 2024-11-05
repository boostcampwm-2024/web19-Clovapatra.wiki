# 🛠️ AGT - Automatic Git & Github Tool

AGT(Automatic Git & Github Tool)는 GitHub Issue 기반의 브랜치 관리를 자동화하는 도구입니다.

## 📋 목차
- [사전 준비사항](#사전-준비사항)
- [설치 방법](#설치-방법)
  - [MacOS](#-macos)
  - [Windows](#-windows)
- [사용 방법](#사용-방법)
- [명령어 설명](#명령어-설명)
- [동작 예시](#동작-예시)
- [문제 해결](#문제-해결)

## 사전 준비사항
- Git이 설치되어 있어야 합니다
- GitHub 계정이 필요합니다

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
   Invoke-WebRequest -Uri "https://raw.githubusercontent.com/boostcampwm-2024/web19-Clovapatra/refs/heads/main/.agt/agt.ps1"
   ```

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

## 명령어 설명

### 🔍 `agt list`
현재 저장소의 모든 이슈를 번호 순으로 정렬하여 보여줍니다.

### 🌿 `agt branch`
이슈 번호를 입력받아 해당 이슈의 제목을 기반으로 새로운 브랜치를 생성합니다.
- 브랜치 명명 규칙: `feature-{fe/be}-#{issue-number}`
- 소스 브랜치: 
  - FE 이슈: `dev-fe`
  - BE 이슈: `dev-be`

## 동작 예시

### MacOS
```bash
# 이슈 목록 조회
$ agt list
#1 [FE] 로그인 페이지 구현
#2 [BE] 사용자 인증 API 개발
#3 [FE] 회원가입 폼 유효성 검사

# 브랜치 생성
$ agt branch
Select issue number: 1
Creating and switching to branch: feature-fe-#1 from dev-fe
Successfully created and switched to branch: feature-fe-#1
```

### Windows
```powershell
# 이슈 목록 조회
PS C:\project> agt list
#1 [FE] 로그인 페이지 구현
#2 [BE] 사용자 인증 API 개발
#3 [FE] 회원가입 폼 유효성 검사

# 브랜치 생성
PS C:\project> agt branch
Select issue number: 1
Creating and switching to branch: feature-fe-#1 from dev-fe
Successfully created and switched to branch: feature-fe-#1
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

### 🔄 권한 문제 해결

#### MacOS
```bash
# 스크립트 실행 권한 부여
chmod +x ~/agt-tool/agt.sh
```

#### Windows
```powershell
# PowerShell 실행 정책 변경 (관리자 권한 필요)
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

### 🔄 Windows에서 'agt' 명령어가 인식되지 않는 경우
1. PowerShell을 완전히 종료했다가 다시 실행
2. 환경 변수가 제대로 설정되었는지 확인:
   ```powershell
   $env:Path -split ';'
   ```
   위 명령어를 실행했을 때 `%USERPROFILE%\agt-tool` 또는 실제 경로가 목록에 있어야 함
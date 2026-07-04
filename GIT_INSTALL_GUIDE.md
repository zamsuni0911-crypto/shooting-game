# Git 설치 방법 (Windows)

## ❌ 현재 상태
Git이 Windows에 설치되지 않았습니다.

## ✅ 해결 방법

### 방법 1: Git 공식 설치파일로 설치 (권장)

1. **다운로드**:
   - https://git-scm.com/download/win 에서 최신 버전 다운로드
   - 또는 직접 다운로드: https://github.com/git-for-windows/git/releases/download/v2.45.0.windows.1/Git-2.45.0-64-bit.exe

2. **설치**:
   - 다운로드한 .exe 파일 실행
   - 모든 설정에서 기본값(Next) 선택
   - "Use Git from the Windows Command Prompt" 선택
   - 설치 완료

3. **확인**:
   - PowerShell 재시작
   - 다음 명령어 실행:
   ```powershell
   git --version
   ```

### 방법 2: Chocolatey로 설치 (빠름)

```powershell
# 관리자 권한으로 PowerShell 실행 후:
choco install git
```

### 방법 3: Scoop으로 설치

```powershell
scoop install git
```

---

## 🔧 설치 후 Git 초기 설정

Git 설치 완료 후 다음을 실행하세요:

```powershell
# GitHub 이메일 설정
git config --global user.email "your-email@example.com"

# GitHub 사용자명 설정
git config --global user.name "Your Username"

# 확인
git config --global --list
```

---

## 📝 설치 완료 후 실행할 명령어

Git 설치가 완료되면 다음을 PowerShell에서 실행하세요:

```powershell
cd "c:\Users\user\Desktop\바이브\슈팅게임"
git init
git add .
git commit -m "Initial commit: 갤러그 스타일 슈팅게임"
git remote add origin https://github.com/zamsuni0911-crypto/ojh.git
git branch -m main
git push -u origin main
```

> **주의**: 처음 push 할 때 GitHub 로그인이 필요할 수 있습니다.
> 브라우저 팝업에서 계정으로 로그인하거나 Personal Access Token을 사용하세요.

---

**Git 설치가 완료되면 위 명령어들을 실행하세요!**

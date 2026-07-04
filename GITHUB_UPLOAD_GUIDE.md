# GitHub 업로드 가이드

## 전제 조건
- GitHub 계정 (없으면 https://github.com 에서 무료 가입)
- Git 설치 (https://git-scm.com/download)

---

## 📋 단계별 가이드

### 1단계: GitHub 저장소 생성

1. GitHub 로그인 (https://github.com)
2. 우측 상단 '+' 버튼 클릭
3. **New repository** 선택
4. 저장소 설정:
   - **Repository name**: `shooting-game` (또는 원하는 이름)
   - **Description**: `갤라가 스타일 슈팅게임 - HTML5 Canvas`
   - **Public** 선택 (공개)
   - **Add a README file**: 체크 해제 (우리가 이미 만들었음)
   - **Create repository** 클릭

5. 저장소 URL 복사 (예: `https://github.com/username/shooting-game.git`)

---

### 2단계: 로컬 Git 설정 및 업로드

PowerShell에서 다음 명령어 실행:

```powershell
# 게임 폴더로 이동
cd "c:\Users\user\Desktop\바이브\슈팅게임"

# Git 초기화
git init

# 모든 파일 추가
git add .

# 첫 번째 커밋
git commit -m "Initial commit: 갤라가 스타일 슈팅게임 v1.0"

# 원격 저장소 연결 (아래 URL은 자신의 저장소 URL로 변경)
git remote add origin https://github.com/username/shooting-game.git

# branch 이름 변경 (main으로 통일)
git branch -m main

# 업로드
git push -u origin main
```

---

### 3단계: GitHub 확인

1. GitHub 저장소 페이지 새로고침
2. 다음 파일들이 보이면 성공:
   - `index.html`
   - `README.md`
   - `게임_사양서.md`

---

## ✅ 업로드된 파일 목록

현재 업로드되는 파일:

| 파일 | 설명 |
|------|------|
| `index.html` | 게임 실행 파일 (모든 로직 포함) |
| `README.md` | 게임 소개 및 실행 가이드 |
| `게임_사양서.md` | 게임 완전 사양서 |

---

## 🔗 업로드 후 공유

저장소가 공개(Public)이면 다른 사람들은 이렇게 접근 가능:

### 웹에서 보기
```
https://github.com/username/shooting-game
```

### 원본 파일 다운로드
```
https://raw.githubusercontent.com/username/shooting-game/main/index.html
```

### GitHub Pages로 게임 실행 (선택사항)

저장소 설정에서 GitHub Pages 활성화:
1. Settings → Pages
2. Source: `main` branch 선택
3. 저장

그러면 이 URL에서 게임을 직접 실행 가능:
```
https://username.github.io/shooting-game/
```

---

## 🚨 문제 해결

### 문제: "Git is not recognized"
**해결**: Git 설치 후 PowerShell 재시작

### 문제: "fatal: Not a git repository"
**해결**: `git init` 명령어 실행

### 문제: "connection refused" 또는 "fatal: unable to access"
**해결**: 
1. GitHub.com 접속 확인
2. 원격 URL 올바른지 확인: `git remote -v`
3. 필요시 HTTPS 대신 SSH 사용

### 문제: 한글 파일명 (게임_사양서.md) 업로드 안 됨
**해결**: Git 설정:
```powershell
git config --global core.quotepath false
```

---

## 📚 업로드 후 필요한 작업 (선택사항)

### 1. GitHub Pages 설정으로 게임 웹호스팅
- 저장소 Settings → Pages → Branch 설정
- 무료 HTTPS 호스팅 제공

### 2. .gitignore 추가
```
# .gitignore 파일 생성 (선택사항)
node_modules/
dist/
.DS_Store
```

### 3. 라이선스 추가
- MIT 라이선스 이미 포함 (README.md에)

---

## 💡 Git 기본 명령어 (추후 수정 시)

```powershell
# 파일 수정 후 업데이트하려면:
git add .
git commit -m "설명: 무엇을 수정했는지"
git push origin main

# 현재 상태 확인:
git status

# 커밋 로그 보기:
git log

# 원격 저장소 정보 확인:
git remote -v
```

---

## ✨ 완료!

이제 GitHub에 게임이 공개되었습니다. 친구들과 링크를 공유하면 누구나 게임을 볼 수 있습니다!

**공유 링크**: `https://github.com/username/shooting-game`

---

## 🔗 참고 자료

- [GitHub 공식 가이드](https://docs.github.com/en/get-started)
- [Git 설명서](https://git-scm.com/doc)
- [GitHub Pages 설정](https://docs.github.com/en/pages/getting-started-with-github-pages)

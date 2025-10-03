# GitHub Pages 배포 가이드 📖

이 문서는 Jaeh의 블로그를 GitHub Pages에 배포하는 방법을 단계별로 설명합니다.

## 🎯 배포 방법 선택

### 옵션 1: 사용자 사이트 (추천)
- URL: `https://your-username.github.io`
- 저장소 이름: `your-username.github.io`
- 더 간단한 URL

### 옵션 2: 프로젝트 사이트
- URL: `https://your-username.github.io/repository-name`
- 저장소 이름: 아무거나 가능
- 여러 프로젝트 사이트 운영 가능

---

## 📋 사전 준비사항

- [x] GitHub 계정
- [x] Git 설치
- [x] Ruby 및 Bundler 설치 (로컬 테스트용)

---

## 🚀 배포 단계

### 1단계: GitHub 저장소 생성

1. [GitHub](https://github.com) 로그인
2. 오른쪽 상단 `+` → `New repository` 클릭
3. 저장소 이름 입력:
   - **사용자 사이트**: `your-username.github.io`
   - **프로젝트 사이트**: 원하는 이름 입력
4. `Public` 선택
5. `Create repository` 클릭

### 2단계: _config.yml 수정

프로젝트 루트의 `_config.yml` 파일을 열고 다음을 수정:

#### 사용자 사이트의 경우:
```yaml
title: "Jaeh's Blog"
description: > 
  안녕하세요! 제 개인 블로그입니다.

author: Jaeh
email: your-email@example.com
github_username: your-github-username

baseurl: ""
url: "https://your-github-username.github.io"
```

#### 프로젝트 사이트의 경우:
```yaml
title: "Jaeh's Blog"
description: > 
  안녕하세요! 제 개인 블로그입니다.

author: Jaeh
email: your-email@example.com
github_username: your-github-username

baseurl: "/repository-name"
url: "https://your-github-username.github.io"
```

### 3단계: Git 초기화 및 커밋

```bash
# Git 저장소 초기화
git init

# 모든 파일 스테이징
git add .

# 첫 커밋
git commit -m "Initial commit: Jekyll blog setup"

# 기본 브랜치를 main으로 변경
git branch -M main
```

### 4단계: 원격 저장소 연결

```bash
# GitHub 저장소 URL로 변경하세요
git remote add origin https://github.com/your-username/your-repo.git

# 원격 저장소에 푸시
git push -u origin main
```

### 5단계: GitHub Pages 활성화

1. GitHub 저장소 페이지로 이동
2. `Settings` 탭 클릭
3. 왼쪽 메뉴에서 `Pages` 클릭
4. `Source` 섹션에서:
   - `GitHub Actions` 선택
5. 자동으로 배포가 시작됩니다!

### 6단계: 배포 확인

1. `Actions` 탭에서 워크플로우 진행 상황 확인
2. 녹색 체크마크가 나타나면 배포 완료
3. 브라우저에서 접속:
   - 사용자 사이트: `https://your-username.github.io`
   - 프로젝트 사이트: `https://your-username.github.io/repository-name`

---

## 🔄 블로그 업데이트하기

새로운 포스트를 작성하거나 수정한 후:

```bash
# 변경사항 확인
git status

# 변경된 파일 스테이징
git add .

# 커밋
git commit -m "Add new post: 포스트 제목"

# 푸시
git push origin main
```

푸시하면 자동으로 GitHub Actions가 실행되어 사이트가 업데이트됩니다!

---

## 🛠️ 로컬에서 테스트하기

배포 전에 로컬에서 확인하고 싶다면:

```bash
# 의존성 설치
bundle install

# 로컬 서버 실행
bundle exec jekyll serve

# 브라우저에서 접속
# http://localhost:4000
```

프로젝트 사이트의 경우 baseurl을 포함하여 실행:

```bash
bundle exec jekyll serve --baseurl "/repository-name"
```

---

## ⚙️ 커스텀 도메인 설정 (선택사항)

자신의 도메인을 사용하고 싶다면:

### 1단계: 도메인 구매
- Namecheap, GoDaddy, Cloudflare 등에서 도메인 구매

### 2단계: DNS 설정

도메인 제공업체의 DNS 설정에서:

```
Type: A
Host: @
Value: 185.199.108.153

Type: A
Host: @
Value: 185.199.109.153

Type: A
Host: @
Value: 185.199.110.153

Type: A
Host: @
Value: 185.199.111.153

Type: CNAME
Host: www
Value: your-username.github.io
```

### 3단계: GitHub 설정

1. 저장소의 `Settings` → `Pages`
2. `Custom domain`에 도메인 입력 (예: `example.com`)
3. `Save` 클릭
4. `Enforce HTTPS` 체크

### 4단계: CNAME 파일 생성

프로젝트 루트에 `CNAME` 파일 생성:

```
example.com
```

커밋하고 푸시:

```bash
git add CNAME
git commit -m "Add custom domain"
git push origin main
```

---

## 🐛 문제 해결

### 배포 실패

1. `Actions` 탭에서 에러 로그 확인
2. `_config.yml` 설정 확인
3. Gemfile이 올바른지 확인

### 404 오류

1. `_config.yml`의 `baseurl` 확인
2. 프로젝트 사이트는 `/repository-name` 필요
3. 사용자 사이트는 `""` (빈 문자열)

### 스타일이 적용되지 않음

1. `baseurl` 설정 확인
2. 브라우저 캐시 삭제 후 새로고침
3. 개발자 도구에서 CSS 파일 로드 확인

### 로컬에서 실행 안됨

```bash
# 의존성 다시 설치
bundle clean --force
bundle install

# Jekyll 재설치
gem install jekyll bundler

# 다시 시도
bundle exec jekyll serve
```

---

## 📚 유용한 명령어

```bash
# 의존성 업데이트
bundle update

# Jekyll 버전 확인
bundle exec jekyll --version

# 빌드만 하기 (서버 실행 안함)
bundle exec jekyll build

# 초안(draft) 포함하여 실행
bundle exec jekyll serve --drafts

# 특정 포트로 실행
bundle exec jekyll serve --port 4001

# 빌드 파일 정리
bundle exec jekyll clean
```

---

## 📖 추가 자료

- [Jekyll 공식 문서](https://jekyllrb.com/docs/)
- [GitHub Pages 문서](https://docs.github.com/en/pages)
- [GitHub Actions 문서](https://docs.github.com/en/actions)
- [Jekyll 한국어 문서](https://jekyllrb-ko.github.io/)

---

## 💡 팁

1. **정기적인 백업**: GitHub 외에도 백업 보관
2. **브랜치 활용**: 큰 변경사항은 별도 브랜치에서 작업
3. **로컬 테스트**: 배포 전 항상 로컬에서 확인
4. **커밋 메시지**: 명확한 커밋 메시지 작성
5. **SEO 최적화**: 메타 태그와 description 활용

---

문의사항이나 문제가 있으면 [GitHub Issues](https://github.com/mkchoi212/paper-jekyll-theme/issues)를 참고하세요!

Happy blogging! 🎉


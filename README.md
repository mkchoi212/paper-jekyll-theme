# Jaeh's Blog 🌟

Paper Jekyll Theme을 기반으로 한 개인 블로그입니다.

## 🚀 빠른 시작

### 로컬에서 실행하기

1. **의존성 설치**
```bash
bundle install
```

2. **로컬 서버 실행**
```bash
bundle exec jekyll serve
```

3. 브라우저에서 `http://localhost:4000` 접속

### Windows에서 실행

```powershell
bundle install
bundle exec jekyll serve
```

## 📝 블로그 포스트 작성하기

### 새 포스트 만들기

`_posts` 폴더에 `YYYY-MM-DD-제목.md` 형식으로 파일을 생성합니다.

**예시**: `2025-10-03-my-first-post.md`

```markdown
---
layout: post
title: "첫 번째 블로그 포스트"
description: "블로그를 시작합니다!"
date: 2025-10-03
tags: [blog, introduction]
comments: true
---

여기에 내용을 작성하세요!
```

### 포스트 프론트매터 설명

- `layout`: 레이아웃 타입 (보통 'post')
- `title`: 포스트 제목
- `description`: 포스트 설명 (SEO용)
- `date`: 작성 날짜 (YYYY-MM-DD)
- `tags`: 태그 목록 (배열 형태)
- `comments`: 댓글 활성화 여부 (true/false)

## 🌐 배포하기

### 배포 옵션

이 블로그는 여러 플랫폼에 배포할 수 있습니다:

| 플랫폼 | 속도 | 난이도 | 추천 |
|--------|------|--------|------|
| **Vercel** | ⚡⚡⚡ | 쉬움 | ✅ 추천 |
| **GitHub Pages** | ⚡⚡ | 쉬움 | ✅ |

### 🚀 Vercel 배포 (추천)

#### 빠른 배포
1. GitHub에 코드 푸시
2. [Vercel.com](https://vercel.com) 로그인
3. GitHub 저장소 import
4. Deploy 클릭! 

자세한 가이드: **[VERCEL_DEPLOY.md](VERCEL_DEPLOY.md)** 참고

#### CLI로 배포
```bash
npm install -g vercel
vercel login
vercel --prod
```

---

## 🌐 GitHub Pages 배포하기

### 1단계: GitHub 저장소 생성

1. GitHub에서 새 저장소 생성
2. 저장소 이름: `your-username.github.io` (사용자 사이트) 또는 아무 이름 (프로젝트 사이트)

### 2단계: _config.yml 수정

`_config.yml` 파일에서 다음 항목을 수정하세요:

```yaml
# 사용자 사이트의 경우 (your-username.github.io)
baseurl: ""
url: "https://your-username.github.io"

# 프로젝트 사이트의 경우 (your-username.github.io/repository-name)
baseurl: "/repository-name"
url: "https://your-username.github.io"

# 개인 정보
author: Your Name
email: your-email@example.com
github_username: your-github-username
```

### 3단계: 코드 푸시

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/your-username/your-repo.git
git push -u origin main
```

### 4단계: GitHub Pages 활성화

1. GitHub 저장소 페이지로 이동
2. `Settings` → `Pages` 클릭
3. `Source`를 `GitHub Actions`로 설정
4. 자동으로 배포가 시작됩니다!

몇 분 후 `https://your-username.github.io`에서 블로그를 확인할 수 있습니다.

## ⚙️ 커스터마이징

### 사이트 정보 변경

`_config.yml` 파일을 수정하여 블로그 제목, 설명, 저자 정보 등을 변경할 수 있습니다.

### 스타일 변경

- `_sass/` 폴더의 SCSS 파일을 수정하여 스타일 커스터마이징
- `css/main.scss`가 메인 스타일 파일입니다

### Google Analytics 추가

`_config.yml`에서 Google Analytics ID를 설정하세요:

```yaml
google_analytics_id: UA-XXXXXXXXX-X
```

### Disqus 댓글 추가

`_config.yml`에서 Disqus ID를 설정하세요:

```yaml
disqus_id: your-disqus-shortname
```

## 📁 프로젝트 구조

```
.
├── _config.yml          # 블로그 설정 파일
├── _includes/           # 재사용 가능한 HTML 조각
├── _layouts/            # 페이지 레이아웃
├── _posts/              # 블로그 포스트 (마크다운)
├── _pages/              # 정적 페이지 (About, Projects 등)
├── _sass/               # SCSS 스타일 파일
├── assets/              # 이미지, 파일 등
├── css/                 # 컴파일된 CSS
└── .github/workflows/   # GitHub Actions 설정
```

## 🛠️ 문제 해결

### 빌드 오류

```bash
bundle update
bundle exec jekyll clean
bundle exec jekyll serve
```

### Windows에서 인코딩 오류

파일을 UTF-8 인코딩으로 저장하세요.

## 📚 참고 자료

- [Jekyll 공식 문서](https://jekyllrb.com/docs/)
- [GitHub Pages 문서](https://docs.github.com/en/pages)
- [Original Paper Theme](https://github.com/mkchoi212/paper-jekyll-theme)

## 📄 라이선스

이 테마는 MIT 라이선스를 따릅니다. [LICENSE](LICENSE) 파일을 참조하세요.

---

Made with ❤️ using [Paper Jekyll Theme](https://github.com/mkchoi212/paper-jekyll-theme)

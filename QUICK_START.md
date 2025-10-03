# 🚀 빠른 시작 가이드

5분 안에 블로그를 배포해보세요!

## 🎯 배포 방법 선택

- **Vercel** (추천): 초고속, 프리뷰 배포, 상세한 분석 ⚡
- **GitHub Pages**: 간단하고 무료, GitHub 통합

---

## ⚡ 빠른 배포 (Vercel 추천)

### 1️⃣ GitHub에 푸시

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/your-username/blog.git
git push -u origin main
```

### 2️⃣ Vercel 배포

1. [Vercel.com](https://vercel.com) 가입/로그인
2. **New Project** → GitHub 저장소 선택
3. **Deploy** 클릭
4. 완료! 🎉 `https://your-blog.vercel.app`에서 확인

**또는 CLI로:**
```bash
npm install -g vercel
vercel login
vercel --prod
```

> 자세한 내용: [VERCEL_DEPLOY.md](VERCEL_DEPLOY.md)

---

## ⚡ 빠른 배포 (GitHub Pages)

### 1️⃣ 설정 파일 수정

`_config.yml` 파일을 열고 다음 항목만 수정하세요:

```yaml
# 블로그 정보
title: "내 블로그 제목"
description: "블로그 설명"

# 개인 정보
author: 내 이름
email: my-email@example.com
github_username: 내github아이디

# GitHub Pages 설정
baseurl: ""  # 사용자 사이트(username.github.io)인 경우
url: "https://내github아이디.github.io"
```

### 2️⃣ GitHub에 푸시

```bash
# GitHub에서 새 저장소 생성 (이름: your-username.github.io)

# Git 초기화 및 푸시
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/your-username/your-username.github.io.git
git push -u origin main
```

### 3️⃣ GitHub Pages 활성화

1. GitHub 저장소 → **Settings** → **Pages**
2. Source: **GitHub Actions** 선택
3. 완료! 🎉

몇 분 후 `https://your-username.github.io`에서 확인하세요!

---

## 💻 로컬에서 실행

```bash
# 의존성 설치
bundle install

# 서버 실행
bundle exec jekyll serve

# 브라우저에서 접속
# http://localhost:4000
```

---

## ✍️ 새 포스트 작성

1. `_posts` 폴더에 `2025-10-03-제목.md` 파일 생성
2. 다음 형식으로 작성:

```markdown
---
layout: post
title: "포스트 제목"
date: 2025-10-03
tags: [태그1, 태그2]
---

내용을 작성하세요!
```

3. Git에 푸시:

```bash
git add .
git commit -m "Add new post"
git push
```

자동으로 배포됩니다! ✨

---

## 📚 더 자세한 가이드

- [README.md](README.md) - 전체 사용 가이드
- [DEPLOY.md](DEPLOY.md) - 상세 배포 가이드

---

## 🆘 문제 해결

### 배포가 안돼요!
- Actions 탭에서 에러 확인
- `_config.yml` 문법 확인

### 스타일이 깨져요!
- `baseurl` 설정 확인
- 브라우저 캐시 삭제

### 로컬 실행 오류
```bash
bundle install
bundle exec jekyll serve
```

---

더 많은 도움이 필요하면 [DEPLOY.md](DEPLOY.md)를 참고하세요!


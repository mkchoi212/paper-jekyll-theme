# Vercel 배포 가이드 🚀

Vercel을 사용하여 블로그를 빠르게 배포하는 방법을 안내합니다!

## ✨ Vercel의 장점

- ⚡ 초고속 글로벌 CDN
- 🔄 Git Push 시 자동 배포
- 🌐 무료 SSL 인증서
- 📊 배포 분석 및 모니터링
- 🎯 프리뷰 배포 기능
- 🆓 개인 프로젝트 무료

---

## 🚀 방법 1: Vercel 웹사이트 연동 (추천)

### 1단계: GitHub 저장소 생성 및 푸시

```bash
# Git 초기화
git init

# 모든 파일 추가
git add .

# 커밋
git commit -m "Initial commit: Jekyll blog for Vercel"

# GitHub 저장소 생성 후 연결 (저장소 이름은 아무거나 가능)
git remote add origin https://github.com/your-username/your-blog.git
git branch -M main
git push -u origin main
```

### 2단계: Vercel에 로그인

1. [Vercel 웹사이트](https://vercel.com) 접속
2. **Sign Up** 또는 **Log In**
3. **Continue with GitHub** 선택

### 3단계: 프로젝트 가져오기

1. 대시보드에서 **Add New...** → **Project** 클릭
2. GitHub 저장소 목록에서 블로그 저장소 선택
3. **Import** 클릭

### 4단계: 빌드 설정

Vercel이 자동으로 `vercel.json`을 감지합니다. 만약 설정이 필요하다면:

```
Framework Preset: Other
Build Command: bundle install && bundle exec jekyll build
Output Directory: _site
Install Command: gem install bundler && bundle install
```

### 5단계: 배포!

1. **Deploy** 클릭
2. 빌드 진행 상황 확인
3. 완료! 🎉

배포된 URL (예: `https://your-blog.vercel.app`)에서 확인하세요!

---

## 💻 방법 2: Vercel CLI 사용

### 설치

```bash
# npm 사용
npm install -g vercel

# 또는 yarn 사용
yarn global add vercel
```

### 배포

```bash
# Vercel 로그인
vercel login

# 프로젝트 배포
vercel

# 프로덕션 배포
vercel --prod
```

첫 배포 시 몇 가지 질문이 나옵니다:
- **Set up and deploy?** → Yes
- **Which scope?** → 본인 계정 선택
- **Link to existing project?** → No
- **Project name?** → 원하는 이름 입력
- **Directory?** → `./` (엔터)

---

## ⚙️ 환경 변수 설정 (선택사항)

Vercel 대시보드에서:

1. 프로젝트 선택
2. **Settings** → **Environment Variables**
3. 필요한 변수 추가 (예: API 키, Google Analytics ID 등)

```
JEKYLL_ENV=production
```

---

## 🌐 커스텀 도메인 연결

### 1단계: 도메인 추가

1. Vercel 프로젝트 대시보드
2. **Settings** → **Domains**
3. 도메인 입력 (예: `myblog.com`)
4. **Add** 클릭

### 2단계: DNS 설정

도메인 제공업체에서 DNS 레코드 추가:

**A 레코드:**
```
Type: A
Name: @
Value: 76.76.21.21
```

**CNAME 레코드 (www 서브도메인):**
```
Type: CNAME
Name: www
Value: cname.vercel-dns.com
```

### 3단계: SSL 자동 활성화

Vercel이 자동으로 SSL 인증서를 발급합니다! (Let's Encrypt 사용)

---

## 🔄 자동 배포 설정

Git Push 시 자동으로 배포됩니다:

```bash
# 파일 수정 후
git add .
git commit -m "Update blog post"
git push

# Vercel이 자동으로 배포를 시작합니다!
```

### 브랜치별 배포

- **main/master 브랜치**: 프로덕션 배포
- **다른 브랜치**: 프리뷰 배포 (고유한 URL)

---

## 📊 배포 상태 확인

### 웹 대시보드
1. [Vercel 대시보드](https://vercel.com/dashboard) 접속
2. 프로젝트 선택
3. **Deployments** 탭에서 배포 내역 확인

### CLI
```bash
# 배포 목록 확인
vercel ls

# 최근 배포 URL 확인
vercel inspect
```

---

## 🛠️ 문제 해결

### 빌드 실패

#### Ruby 버전 문제
`.ruby-version` 파일 생성:
```
3.1.0
```

#### Bundler 버전 문제
`Gemfile.lock`을 삭제하고 다시 배포:
```bash
rm Gemfile.lock
git add .
git commit -m "Remove Gemfile.lock"
git push
```

#### 빌드 로그 확인
Vercel 대시보드 → Deployments → 실패한 배포 클릭 → Build Logs 확인

### 404 오류

`vercel.json` 확인:
```json
{
  "cleanUrls": true,
  "trailingSlash": false
}
```

### 스타일이 안 보임

`_config.yml`의 `baseurl` 확인:
```yaml
baseurl: ""  # Vercel은 빈 문자열
url: ""      # 또는 커스텀 도메인
```

---

## 📈 성능 최적화

### 1. 이미지 최적화

`vercel.json`에 추가:
```json
{
  "images": {
    "domains": ["your-domain.com"],
    "deviceSizes": [640, 750, 828, 1080, 1200, 1920],
    "imageSizes": [16, 32, 48, 64, 96, 128, 256, 384]
  }
}
```

### 2. 캐싱 설정

```json
{
  "headers": [
    {
      "source": "/assets/(.*)",
      "headers": [
        {
          "key": "Cache-Control",
          "value": "public, max-age=31536000, immutable"
        }
      ]
    }
  ]
}
```

### 3. 압축 활성화

Vercel이 자동으로 Gzip과 Brotli 압축을 적용합니다!

---

## 🔐 보안 설정

### HTTPS 강제
```json
{
  "redirects": [
    {
      "source": "http://(.*)",
      "destination": "https://$1",
      "permanent": true
    }
  ]
}
```

### 보안 헤더
```json
{
  "headers": [
    {
      "source": "/(.*)",
      "headers": [
        {
          "key": "X-Content-Type-Options",
          "value": "nosniff"
        },
        {
          "key": "X-Frame-Options",
          "value": "DENY"
        },
        {
          "key": "X-XSS-Protection",
          "value": "1; mode=block"
        }
      ]
    }
  ]
}
```

---

## 🎯 프리뷰 배포 활용

Pull Request 생성 시 자동으로 프리뷰 배포:

1. 새 브랜치 생성
```bash
git checkout -b new-feature
```

2. 변경사항 커밋 및 푸시
```bash
git add .
git commit -m "Add new feature"
git push origin new-feature
```

3. GitHub에서 Pull Request 생성
4. Vercel이 자동으로 프리뷰 URL 생성
5. PR에 댓글로 프리뷰 링크 추가

---

## 📱 Vercel 모바일 앱

iOS/Android 앱으로 배포 상태 모니터링:
- [iOS App Store](https://apps.apple.com/app/vercel/id1538062554)
- [Google Play Store](https://play.google.com/store/apps/details?id=com.vercel.app)

---

## 💰 요금제

### Hobby (무료)
- ✅ 무제한 프로젝트
- ✅ 무제한 배포
- ✅ 100 GB 대역폭/월
- ✅ 커스텀 도메인
- ✅ SSL 인증서

### Pro ($20/월)
- ✅ Hobby의 모든 기능
- ✅ 1 TB 대역폭/월
- ✅ 팀 협업 기능
- ✅ 우선 지원

개인 블로그는 **Hobby 플랜**으로 충분합니다!

---

## 🆚 GitHub Pages vs Vercel

| 기능 | GitHub Pages | Vercel |
|------|-------------|--------|
| 속도 | 빠름 | **매우 빠름** ✨ |
| 빌드 시간 | 느림 | **빠름** ⚡ |
| 배포 | 자동 | **자동** |
| 커스텀 도메인 | ✅ | ✅ |
| SSL | ✅ | ✅ |
| 프리뷰 배포 | ❌ | **✅** 🎯 |
| 분석 | 제한적 | **상세함** 📊 |
| 가격 | 무료 | 무료 |

---

## 🎓 추가 리소스

- [Vercel 공식 문서](https://vercel.com/docs)
- [Jekyll on Vercel 가이드](https://vercel.com/guides/deploying-jekyll-with-vercel)
- [Vercel CLI 문서](https://vercel.com/docs/cli)
- [Vercel Community](https://github.com/vercel/vercel/discussions)

---

## 🚨 중요 체크리스트

배포 전 확인사항:

- [ ] `_config.yml`에서 `baseurl: ""` 설정
- [ ] `vercel.json` 파일 존재
- [ ] `.gitignore`에 `_site/` 포함
- [ ] GitHub 저장소에 코드 푸시
- [ ] Vercel 계정 생성 및 로그인
- [ ] 프로젝트 import 완료

---

## 💡 프로 팁

1. **빠른 배포**: Vercel CLI 사용 (`vercel --prod`)
2. **로컬 테스트**: 배포 전 `bundle exec jekyll serve`로 확인
3. **브랜치 보호**: main 브랜치에 직접 푸시하지 말고 PR 사용
4. **모니터링**: Vercel 대시보드에서 트래픽 확인
5. **백업**: GitHub 저장소가 백업 역할

---

## 🎉 완료!

이제 Vercel로 블로그를 배포할 준비가 되었습니다!

```bash
# 간단한 3단계
vercel login
vercel
vercel --prod
```

또는 [Vercel 웹사이트](https://vercel.com)에서 GitHub 저장소를 연동하세요!

궁금한 점이 있으면 언제든 물어보세요! 🚀✨


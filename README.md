# 🎬 Cinepals

한국 영화 커뮤니티 플랫폼 - 영화 정보 조회, 예매, 커뮤니티, AI 추천 서비스를 제공하는 웹 애플리케이션

![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)

## 📋 목차

- [주요 기능](#주요-기능)
- [기술 스택](#기술-스택)
- [시작하기](#시작하기)
- [설정](#설정)
- [프로젝트 구조](#프로젝트-구조)
- [API 연동](#api-연동)
- [기여하기](#기여하기)
- [라이선스](#라이선스)

## ✨ 주요 기능

### 🎥 영화 정보
- **실시간 박스오피스**: KOBIS API를 통한 현재 상영 중인 영화 정보
- **개봉 예정 영화**: KMDb API를 통한 개봉 예정 영화 조회
- **영화 상세 정보**: 포스터, 줄거리, 출연진, 감독, 장르 등 상세 정보 제공
- **영화 검색**: 제목, 장르별 영화 검색 기능

### 👥 커뮤니티
- **게시판**: 영화 관련 게시글 작성 및 조회
- **댓글 시스템**: 게시글 및 영화에 대한 댓글 작성
- **리뷰 작성**: 영화에 대한 리뷰 및 평점 작성
- **신고 시스템**: 부적절한 게시글 신고 기능

### 🤖 AI 기능
- **AI 챗봇**: Google Gemini API 기반 영화 정보 챗봇
- **AI 영화 추천**: 사용자 취향 기반 영화 추천

### 👤 사용자 기능
- **회원가입/로그인**: 이메일 기반 회원 시스템
- **마이페이지**: 프로필 관리, 작성한 댓글/리뷰 조회
- **프로필 이미지**: 프로필 사진 업로드 및 관리
- **알림 시스템**: 댓글, 좋아요 등 알림 기능

### 🎯 관리자 기능
- **회원 관리**: 회원 조회, 정지, 복구 기능
- **게시글 관리**: 신고된 게시글 처리
- **이벤트 관리**: 영화관 이벤트 등록 및 관리

### 🗺️ 기타 기능
- **카카오맵 연동**: 영화관 위치 검색
- **다크/라이트 테마**: 사용자 테마 선택
- **반응형 디자인**: 모바일 및 데스크톱 지원

## 🛠️ 기술 스택

### Backend
- **PHP 7.4+**: 서버 사이드 로직
- **MySQL**: 데이터베이스
- **RESTful API**: 외부 API 연동

### Frontend
- **HTML5 / CSS3**: 마크업 및 스타일링
- **JavaScript (Vanilla)**: 클라이언트 사이드 로직
- **SCSS**: CSS 전처리기
- **Font Awesome**: 아이콘

### External APIs
- **KOBIS API**: 영화진흥위원회 영화 정보
- **KMDb API**: 한국영화데이터베이스
- **Google Gemini API**: AI 챗봇 및 추천
- **Kakao Map API**: 지도 서비스

## 🚀 시작하기

### 필수 요구사항

- PHP 7.4 이상
- MySQL 5.7 이상 (또는 MariaDB 10.2 이상)
- Apache/Nginx 웹 서버
- cURL 확장 모듈
- GD 라이브러리 (이미지 처리용)

### 설치 방법

1. **저장소 클론**
   ```bash
   git clone https://github.com/yourusername/cinepals.git
   cd cinepals
   ```

2. **데이터베이스 설정**
   ```bash
   # MySQL에 데이터베이스 생성
   mysql -u root -p < moviedb.sql
   ```

3. **설정 파일 생성**
   ```bash
   cp config.example.php config.php
   ```

4. **설정 파일 편집**
   
   `config.php` 파일을 열어 다음 정보를 입력하세요:
   - 데이터베이스 연결 정보
   - API 키 (KOBIS, KMDb, Gemini, Kakao Map)
   - 관리자 비밀번호

   자세한 설정 방법은 [README_CONFIG.md](README_CONFIG.md)를 참고하세요.

5. **웹 서버 설정**
   
   Apache의 경우 `.htaccess` 파일이 필요할 수 있습니다.
   Nginx의 경우 적절한 설정이 필요합니다.

6. **파일 권한 설정**
   ```bash
   chmod 755 uploads/profiles
   ```

## ⚙️ 설정

### API 키 발급

프로젝트를 실행하기 위해 다음 API 키가 필요합니다:

1. **KOBIS API**
   - 발급 사이트: http://www.kobis.or.kr/kobisopenapi/homepg/apiservice/searchService.do
   - 무료 제공

2. **KMDb API**
   - 발급 사이트: https://www.kmdb.or.kr/info/api/apiMain
   - 무료 제공

3. **Google Gemini API**
   - 발급 사이트: https://ai.google.dev/
   - 무료 티어 제공

4. **Kakao Map API**
   - 발급 사이트: https://developers.kakao.com/
   - 무료 제공

### 환경 변수

모든 설정은 `config.php` 파일에서 관리됩니다. **절대 `config.php`를 Git에 커밋하지 마세요!**

## 📁 프로젝트 구조

```
Cinepals/
├── inc/                    # 공통 인클루드 파일
│   ├── db.php             # 데이터베이스 연결
│   ├── session.php        # 세션 관리
│   ├── header.php         # 헤더
│   ├── footer.php         # 푸터
│   ├── gemini_api.php     # Gemini API 연동
│   ├── kobis_api.php      # KOBIS API 연동
│   ├── kmdb_api.php       # KMDb API 연동
│   ├── kakaomap_api.php   # 카카오맵 API
│   └── movie_api_combined.php  # 영화 API 통합
├── css/                    # 스타일시트
├── js/                     # JavaScript 파일
├── images/                 # 이미지 리소스
├── uploads/                # 업로드된 파일
├── cache/                  # 캐시 파일
├── config.php             # 설정 파일 (Git 제외)
├── config.example.php     # 설정 템플릿
├── index.php              # 메인 페이지
├── movies.php             # 영화 목록
├── movie_detail.php       # 영화 상세
├── community.php          # 커뮤니티
├── ai_chat.php            # AI 챗봇
├── mypage.php             # 마이페이지
└── moviedb.sql            # 데이터베이스 스키마
```

## 🔌 API 연동

### KOBIS API
- 현재 상영 중인 영화 정보
- 박스오피스 데이터
- 영화 상세 정보

### KMDb API
- 영화 메타데이터
- 포스터 이미지
- 출연진 및 감독 정보

### Gemini API
- 자연어 처리
- 영화 추천
- 챗봇 응답

## 🤝 기여하기

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 주요 파일 설명

- `index.php`: 메인 페이지 (현재 상영 영화, 이벤트)
- `movies.php`: 영화 목록 및 검색
- `movie_detail.php`: 영화 상세 정보 및 리뷰
- `community.php`: 커뮤니티 게시판
- `ai_chat.php`: AI 챗봇 인터페이스
- `mypage.php`: 사용자 마이페이지
- `manager_*.php`: 관리자 페이지

## 🔒 보안

- API 키는 `config.php`에 저장되며 Git에 커밋되지 않습니다
- `.gitignore`에 `config.php`가 포함되어 있습니다
- 데이터베이스 연결은 준비된 문(Prepared Statements)을 사용합니다
- 사용자 입력은 적절히 이스케이프 처리됩니다

## 📄 라이선스

이 프로젝트는 교육 목적으로 제작되었습니다.

## 👨‍💻 개발자

프로젝트 개발자 정보를 여기에 추가하세요.

## 🙏 감사의 말

- 영화진흥위원회 (KOBIS)
- 한국영화데이터베이스 (KMDb)
- Google (Gemini API)
- Kakao (Map API)

---

**⚠️ 주의사항**: 이 프로젝트는 교육 목적으로 제작되었으며, 상업적 사용 시 각 API의 이용약관을 확인하세요.


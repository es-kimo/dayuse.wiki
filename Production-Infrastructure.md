# 🏗️ 프로덕션 인프라 아키텍처 (Production Infrastructure)

영구적인 비용 절감과 서비스 안정성을 위해 **Cloudflare + Oracle Cloud Always Free + AWS S3** 조합으로 구축되었습니다.

---

## 📐 인프라 구성도 및 역할

### 1. Frontend: Cloudflare Pages
- **역할**: React Single Page Application (SPA) 정적 에셋 서빙
- **특징**:
  - 글로벌 엣지 CDN 캐싱을 통한 빠른 초기 로딩 속도 제공
  - 무료 자동 SSL/TLS 인증서 발급 및 관리
  - GitHub 저장소(`main` 브랜치)와 연동된 자동 빌드 및 배포 CI/CD 파이프라인 구축

### 2. Backend & Database: Oracle Cloud Always Free (ARM Ampere)
- **컴퓨팅 스펙**: 2 OCPU, 12GB RAM (Oracle Cloud 평생 무료 등급 활용)
- **운영 아키텍처**:
  - `docker-compose.prod.yml` 기반 무중단 컨테이너 운영
  - **API 서버**: Kotlin & Spring Boot 3.3.x 기반 백엔드 애플리케이션 컨테이너
  - **데이터베이스**: MySQL 8.0 컨테이너 (영속 볼륨 마운트 및 데이터 백업 관리)

### 3. Media Storage: AWS S3
- **역할**: 사용자 일일 챌린지 인증 사진 등 미디어 스토리지
- **특징**:
  - **Presigned URL 업로드**: 백엔드 서버 대역폭 및 메모리 부하 없이, 클라이언트(브라우저)에서 S3로 직접 안전하게 사진 업로드 수행
  - 유효기간이 제한된 임시 업로드 서명을 발급하여 보안성 확보

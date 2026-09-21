# 🎓 엔지니어링 학습 포인트 & 아키텍처 회고 (Engineering Learnings)

DayUse 서비스를 설계하고 구현하며 얻은 아키텍처 의사결정, 도메인 모델링, 동시성 제어 및 인프라 표준화 학습 포인트를 기록합니다.

---

## 📌 v0.1.0 학습 포인트

### 1. User와 Group의 N:M 관계 모델링
- 단순 `@ManyToMany` 매핑 대신 `GroupMember` 연결 엔티티를 명시적으로 도입.
- 역할(Host/Member), 가입 일시, 정산 관련 속성 등 그룹 내 멤버십에 종속된 비즈니스 데이터를 유연하게 확장 가능하도록 설계.

### 2. 복합 유니크 제약조건을 통한 Race Condition 방어
- 초대 링크를 통한 동시 가입 요청 시 발생할 수 있는 중복 가입 race condition 방지.
- 애플리케이션 레벨의 검증과 함께 DB 레벨에서 `(group_id, user_id)` 복합 유니크 인덱스를 적용하여 데이터 무결성 보장.

### 3. CQRS 관점의 DML 사이드이펙트 제거
- 일일 기록 단순 조회 API가 DB 변경(지연 생성)을 일으키지 않도록 순수 읽기 전용(`readOnly = true`) 트랜잭션으로 엄격히 분리.
- 상태 조회와 일일 레코드 생성 책임의 경계를 명확화.

### 4. 비관적 락(Pessimistic Lock)을 통한 정산 동시성 제어
- 모임장의 중복 클릭, 네트워크 지연에 따른 재시도 등으로 발생할 수 있는 이중 승인/취소 방지.
- `PESSIMISTIC_WRITE` 락을 활용하여 동일 정산 보고서에 대한 동시 트랜잭션을 직렬화 처리.

### 5. 비용 제로 지향 프로덕션 인프라 아키텍처
- Cloudflare Pages(프론트엔드) + Oracle Cloud Always Free ARM(백엔드/DB) + AWS S3 Presigned URL(사진 직업로드) 구조 채택.
- 상세 구성 및 배포 파이프라인은 [🏗️ 프로덕션 인프라 아키텍처](Production-Infrastructure) 문서를 참고합니다.


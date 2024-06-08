# 숙소 예약 서비스
## 개발 환경
- Spring Boot 3.3.0
- JDK 17 (Amazon Coretto version 17.0.9)


## 기능 요구사항
- (체크인, 체크아웃, 요금, 인원)으로 검색
- 숙박 요금 계산 기능
- 숙소 예약, 취소
- 위시리스트 등록 및 해제
- 검색결과를 지도로 표시 (Google 지도 API)
- 채팅 및 알림 기능 구현
- 트래픽 처리를 위한 대기 시스템 기능
- 호스트 API 구현 (숙소 등록 및 관리)
- 관리자 API 구현


## 기술 요구사항
- OAuth / Spring Security 활용 로그인 기능 구현
- JPA + QueryDSL
- BDD 방식으로 테스트 코드 작성
- ec2로 배포
- RDS 사용
- NginX로 80포트로 배포
- 도커로 배포 진행
- HTTPS 적용
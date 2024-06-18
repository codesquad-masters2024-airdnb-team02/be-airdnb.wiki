첫주차 이후 본격적으로 코드 작성을 시작하였습니다.


### API 명세 
https://documenter.getpostman.com/view/23682428/2sA3XSBMC6

### 구현 내용
- 새로운 숙소 생성 기능
- 검색 조건에 따른 `숙소 검색` 기능
	- QueryDsl 적용

- JWT 로그인 기능 구현 
- 댓글 생성 기능 구현
- 댓글의 평점 검증하는 validator 구현


### 구현 진행 중인 사항
- 구글 OAuth2 로그인 기능 구현 중
- 외부 지도 api 사용하여 지도 기반 숙소 검색 결과 응답 기능 구현 예정


#### 검색 조건에 대한 요구사항은 다음과 같이 임의로 정하고 구현하였습니다.
<details>
<summary>검색 조건</summary>

#### 1. 숙박기간
- 필수값 (NN)
- 체크인 날짜를 선택했다면 체크아웃 날짜도 반드시 함께 넘어온다

#### 2. 가격
- NULLABLE
- 최소가격 기본값 : 임의로 정하기
- 최고 가격 기본값: 임의로 정하기
	 - 값이 안와도, 하나만 와도, 둘다 와도 된다.

#### 3. 인원
- NULLABLE
- 기본값 : 1명
</details>

### ERD 변경 사항
- Address가 Accommodation을 조회할 때 Join이 계속 발생해서 Accommodation 안에 Address 정보를 저장
- Address 클래스를 Embeddable 클래스로  Accommodation 클래스에서 관리
![스크린샷 2024-06-18 오후 4 54 58](https://github.com/codesquad-masters2024-airdnb-team02/be-airdnb/assets/85946481/b5941476-e566-419e-9e48-a5aa3852c913)


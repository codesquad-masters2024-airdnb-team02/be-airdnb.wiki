# TDD vs BDD
https://tv.kakao.com/channel/3693125/cliplink/414004682

## What is `testable` code?

테스트 가능한 코드

### pros

모듈의 크기 (역할의 크기)를 작게 만들어 유지보수와 확장에 용이하게 된다

TDD makes code `testable` And naturally the pros of it come along.


# cons
좋은건 알지만
일정에 쫓김, 창작의 고통 등등 --> 비용 >>>>> 필요성


## 💡이러한 cons 를 줄여주는 방법 : BDD

이미 기획서를 통해 작성된 요구사항, 사용자 행위들로 부터 테스트 케이스를 작성하는 것.

기획서를 통한 테스트 케이스 작성
cons
	- 기획서와 코드의 동기화 up
	- 자연스레 기획서에 대한 이해도 up


---

TDD의 테스트 케이스 : 모듈의 기능 확인 목적
BDD의 테스트 케이스 : 시나리오상 주체의 행위를 확인


## 양자택일 관계가 아니다. 상호 보완적 관계이다.

BDD는 시나리오 흐름을 검증해주고 (여러 모듈이 사용될수 있다)
TDD는 각 모듈의 동작을 검증한다

즉 하나의 BDD 테스트 케이스에 여러개의 TDD 테스트 케이스가 붙는 구조.

<img width="1384" alt="스크린샷 2024-06-09 오후 6 34 10 1" src="https://github.com/codesquad-masters2024-airdnb-team02/be-airdnb/assets/85946481/0c3d3966-50d9-4e71-a548-7417f6f0881f">
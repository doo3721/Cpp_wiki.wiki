# 반복자 (Iterator)
---

* Container에 저장된 <u>Element를 순회</u>할 수 있게 도와주는 객체
* STL의 방식대로 자료구조를 액세스 할 수 있다
* Pointer와 유사

---

**Iterator의 성질**
* Container와 Container안의 있는 Element를 구별
* <u>Element의 값을 확인</u>
* Container 안에 있는 <u>Elements 간에 이동</u>할 수 있는 연산을 제공
* Container가 효과적으로 처리할 수 있는 방식으로 가용한 연산들을 한정

---

**Iterator의 종류**
* 입력 반복자 (Input Iterator)
  * 읽기만 가능, 순방향 이동
  * 현 위치의 원소를 한 번만 읽을 수 있다
* 출력 반복자 (Output Iterator)
  * 쓰기만 가능, 순방향 이동
  * 현 위치의 원소를 한번만 쓸 수 있다
* 순방향 반복자 (Forward Iterator)
  * 읽기/쓰기 모두 가능, 순방향 이동
  * 재할당 가능
* <u>양방향 반복자 (Bidirectional Iterator)</u>
  * 읽기/쓰기 모두 가능, 순/역 방향 이동
  * 모든 Container는 <u>양방향 반복자를 기반으로 한다</u>
* <u>임의 접근 반복자 (Random Access Iterator)</u>
  * 읽기/쓰기 모두 가능, 임의 접근
  * 양방향, +,-,+=,-=,[] 연산 가능
  * 배열 기반 Container인 <u>vector와 deque</u>는 임의 접근 반복자를 제공한다

---

**end() 함수는 끝이 아니다**
* end() 함수는 Container의 맨 마지막 Element를 가리키지 않는다
* end()가 가리키는 것은 <u>맨 마지막 Element의 바로 다음번 Element</u>이다
* 이러한 Iterator를 past-the-end iterator라고 부른다
* end() 함수를 통해 얻어지는 결과는 없다
* Element가 없는 Container의 <u>begin()과 end()는 같다</u>

---

출처
* <https://eehoeskrap.tistory.com/263> [Enough is not enough]
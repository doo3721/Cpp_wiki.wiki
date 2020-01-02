# 우선순위 큐 (priority_queue)
---

* 우선순위 큐를 구현한 Container
* 내부 Container는 vector, deque 등으로 바꿀수 있다
* "<algorithm>"의 heap 관련 함수를 사용하여 구현
* 내부 Container의 default는 vector이다
* 비교 연산자의 default는 less이다

---

**priority_queue의 생성**
* Template는 다음과 같다
```
template < typename T,
           typename Container = vector<T>
           typename Compare = less<typename Container::value_type> >
```
* 기본 생성자: **priority_queue < [Data Type] > [변수 이름]**
* 내부 Container 변경: **priority_queue < [Data Type], [Container Type] > [변수 이름]**
* 정렬 기준 변경: **priority_queue < [Data Type], [Container Type], [정렬기준] > [변수 이름]**

---

**priority_queue의 멤버함수**
* bool <u>**empty()**</u> const: 객체가 비어있으면 true
* size_type <u>**size()**</u> const: 원소의 갯수를 반환
* const value_type& <u>**top()**</u> const: 맨 위에 있는 원소를 참조 및 반환
* void <u>**push(const value_type& val)**</u>: 원소를 삽입, 내부적으로는 push_back을 이용
* void <u>**pop()**</u>: 맨 위에 있는 원소를 삭제
  * 내부적으로는 pop_back 함수와 pop_heap 알고리즘을 이용하여 우선순위 큐를 유지
* void <u>**swap(priority& pq)**</u>: 다른 우선순위 큐와 원소들을 교체한다
  * 비어있는 객체와 swap하면 원소를 지우는 것은 물론 메모리도 해제할 수 있다

---

**priority_queue 예제**
```
#include <iostream>
#include <functional>   // greater를 쓰기 위한 library
#include <queue>        // queue library속에 priority_queue가 있다

using namespace std;

int main(void) {

    // greater는 오름차순 정렬이다
    priority_queue<int, vector<int>, greater<int> > pq;
    
    if(pq.empty()) cout << "pq is empty!" << endl;

    pq.push(10);
    if(pq.empty()) cout << "pq is empty!" << endl;
    else cout << "pq top is " << pq.top() << endl;
    
    pq.push(5);
    pq.push(4);
    pq.push(3);
    pq.push(2);
    pq.push(5);
    pq.push(11);

    cout << "pq size is " << pq.size() << endl;

    cout << "pq top is " << pq.top() << endl;
    pq.pop();
    cout << "pq top is " << pq.top() << endl;

    while(!pq.empty()) {
        cout << pq.top() << " ";
        pq.pop();
    }
    cout << endl;

    return 0;
}
```

---

출처
* <https://blockdmask.tistory.com/107?category=249379> [개발자 지망생]
* <https://koosaga.com/9> [구사과]
* <https://hyeonstorage.tistory.com/315> [개발이 하고 싶어요]
* <https://hyeonstorage.tistory.com/324> [개발이 하고 싶어요]

# 정렬 (sort)
---

* algorithm 헤더파일에 존재하는 정렬 알고리즘
* [start, end)의 범위에 있는 element를 정렬해주는 함수
* quick sort 기반, 시간복잡도 nlogn

---

**Sort의 사용**
* Template는 다음과 같다
```
template < typename T>
void sort(T start, T end, Compare comp)
```
* 배열(array) 사용시: **sort(arr+n, arr+m)**
* Container 사용시: **sort(v.begin()+n, v.begin()+m)**
 * n<m
* Compare인자는 less, greater 등 사용 가능
* default는 오름차순(less)
* Compare함수(return bool)를 만들어서 인자에 넣는 것도 가능
* 연산자 오버로딩을 이용해 정렬하는 것도 가능

---

출처
* <https://blockdmask.tistory.com/178> [개발자 지망생]
# What I learned today
### 💡시멘틱 태그

> ✏️ `<section/>` 과 `<article/>` 은 콘텐츠의 성격, `<ul>` 과 `<li>` 는 데이터 구조의 성격을 띈다는 데에서 차이가 있다.
> 
> 
> → `section > ul > li > article`  구조로 사용하자
> 
- `<section/>` : item list
    - `<section className="w-full" aria-label="레이블">`
        
        : 기존 레이아웃을 해치지 않고 감싸준다
        
        : `aria-label` 사용으로 웹 접근성 향상
        
- `<article/>` : item
    - `<article className="...">`
        
        : 기본 속성이 `<div/>` 와 동일하기 때문에 별다른 설정 없이 div 대신 바로 article 쓰면 됨
        
- `<ul>` : item list
    - `<ul className="w-full p-0 m-0">`
        
        : 기본으로 생기는 padding, margin 을 제거한다
        
        : 세로 정렬 원할 시 `flex flex-col` 추가해야 됨!!
        
- `<li>` : item
    - `<li className="w-full list-none">`
        
        : 태그 앞에 기본으로 생기는 점을 제거한다
        
- `<nav/>` : 네비게이션 바
    - `<nav aria-label="레이블" className="...">`
        
        : 기본 속성이 `<div/>` 와 동일, `aria-label` 사용
        

### 💡 border 표시 조건 처리

- 마지막 item이면 항상 border 표시 X
    - `last:border-none` 사용
- n번째 item일 때만 border 표시 X
    - `[&:nth-child(n)]:border-none` 사용

# Challenging (학습하며 어려웠던 점)
- 처음 접하는 용어가 너무 많아서 학습 내용을 이해하는 데에 어려움이 있었다ㅜ
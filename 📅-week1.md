# What I learned today
## Zustand 상태관리

1. create : 스토어 생성기
    - 전역 상태 저장소를 만드는 함수
2. persist : 자동 저장
    - 상태를 localstorage 에 자동으로 저장하고 복원 함

# Challenging (학습하며 어려웠던 점)
- persist 미들웨어의 동작원리 이해하는 것

```jsx
[사용자 클릭]
    ↓
[addItem 호출]
    ↓
[Zustand 상태 업데이트]
    ↓
*[persist 미들웨어 감지]* 
    ↓
[자동으로 localStorage 저장]
    
    
[페이지 새로고침]
    ↓
[persist가 localStorage 확인]
    ↓
[저장된 데이터 있음?]
    ├─ YES → *상태 복원* 
    └─ NO → 초기 상태 사용
```

```jsx
 버튼 클릭
   ↓
 increment() 실행
   ↓
 set() 호출로 count 증가
   ↓
 persist가 감지하고 자동으로 localStorage.setItem() 실행
   ↓
 localStorage에 최신 상태 저장 
```
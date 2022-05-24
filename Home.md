
# ✅ Vue.js를 이용한 To Do List 만들어보기

## Goal

- 클론 코딩을 통해 **Vue.js의 특징**을 살펴본다.
- Vue.js가 **어떻게 동작하는지(LifeCycle)** 파악한다.
- **SPA가 무엇인지** 이해한다.
- 기존에 배웠던 **`HTML`, `CSS`를 복습**한다.
<br>

## Features
- [x] 할 일 추가, 완료, 삭제하기
- [x] 할 일 추가 시, localStorage에 저장하기
- [x] 할 일 생성 시간 추가하기
- [x] 할 일 수정하기
- [x] 카테고리 추가하기
- [ ] 하위 카테고리 만들기(todolist 계층화)
- [x] 새로고침시, localStorage에 저장된 값 불러오기
- [x] 버튼 클릭할 때, 어떤 버튼을 클릭했는지 색 변화주기
- [ ] 컴포넌트 별로 쪼개기
- [ ] 서버 띄우기
<br>

## Installation

0. Vue CLI 패키지를 설치한다.
```bash
npm install -g @vue/cli
```

1. Vue CLI 패키지가 제대로 설치되었는지 확인한다
```bash
vue --version
```

2. 전역 Vue CLI 패키지를 업그레이드한다.
```bash
npm upgrade -g @vue/cli
```

3. 새로운 프로젝트를 설치한다.
```bash
vue create [project name]
```
<br>

## Version

| stack  | version  |
|---|---|
|vue |3.2.13|
|@vue/cli| 5.0.0|
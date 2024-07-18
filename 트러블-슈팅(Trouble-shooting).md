<br/>

## 트러블 슈팅의 목적 🥊




<br/>

## 트러블 슈팅 목록
1. [Error 01: .gitignore 파일에 node_modules를 넣어놨는데 changes에 뜨는 이유](#error-01)
2. [Error 02: Top level await의 사용으로 인한 오류](#error-02)
3. [Error 03: 템플릿 내부의 노드를 찾지 못하는 문제](#error-03)


<br/><br/><br/>

##  Error 01
### .gitignore 파일에 node_modules를 넣어놨는데 changes에 뜨는 이유
- **발생 시점 및 증상**
  - git stash를 한 뒤 병합하기 위해 merge가 아닌 rebase를 사용하였을 때 충돌 발생
<br/>

- **원인**
  - .gitignore 파일이 존재하지 않아 node_modules를 추적하며 충돌이 발생
<br/>

- **해결 방법**
  - 기존의 node_modules 파일을 삭제, .gitignore 파일을 다시 추가하여 node_modules를 추적하지 못하도록 하여 해결

<br/><br/>
<br/><br/>

## Error 02
### Top level await의 사용으로 인한 오류
- **발생 시점 및 증상**
  - Pocket base의 데이터 연동을 위해 전역에서 await을 사용했을 때 vite build 시 오류가 발생
<br/>

- **원인**
  - 전역 컨텍스트에서 await을 사용하여 발생한 문제
<br/>

- **해결 방법**
  - 코드를 즉시 실행 함수로 수정하고 vite build 시 Top level await을 사용할 수 있도록 하는 패키지를 설치하여 해결

<br/><br/>
<br/><br/>

## Error 03
### 템플릿 내부의 노드를 찾지 못하는 문제
- **발생 시점 및 증상**
  - 카드 컴포넌트를 동적으로 insert 하는 와중에 템플릿 내부의 노드를 찾지 못하는 문제가 발생
<br/>

- **원인**
  - 슬라이드가 생성되기 이전에 DOM에 접근하였기 때문에 발생한 문제
<br/>

- **해결 방법**
  - 슬라이드가 형성된 이후 해당 코드를 실행하기 위해 해당 코드를 함수로 만들고, 슬라이드 형성 후 코드에 함수 실행을 추가하여 해결

<br/><br/><br/>

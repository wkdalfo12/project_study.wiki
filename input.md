## 인풋-리서치나 회원가입 양식 등을 만들때 사용 
* html:input 입력을 받는것/양식

* 엘리먼트 `<input />`
* `<fieldset>` 은 인풋을 사용할때 항상 감싸기 

> `<fieldset>` 을 사용할때는 항상 그다음에 `<legend>` 부제목 필수!

### type종류
* text = 텍스트를 입력받을때
* password = 비밀번호 형식으로 텍스트가 비공개
* radio = 단일선택 (여러개 중에 1개만 선택가능)
* checkbox = 다중선택
* button = 범용버튼
* submit = 전송
* reset = 폼의 내용 초기화
* file = 파일/선택 및 업로드 할때 사용

> 예시) `<input type="submit" value="전송" /> `

> 꼭 value 를 적어줘야 어떤 브라우저로 켜도 같은말로 켜짐 

* 인풋의 속성들 정리되어 있는 사이트

> http://www.w3schools.com/tags/att_input_type.asp

### 라벨
* 아이디랑 칸을 이어주는것 ( 아이디부분을 선택해도 칸에 커서가 감 - 편리성 )

> `<label for="userId">아이디</label>`

> `<input type="text" id="userId">`

> label for 부분과 id 부분이 동일해야 라벨로 연결된것임

### ID 
* id 는 숫자만으로는 사용할수 없고 한 페이지에 한번만 생성/ 같은아이디가 2개일수없다

### form
* 처음과 끝에 `<form></form>` 으로 묶어주기 

> 전송/초기화 등이 현실화 됨 - 개발자가 할 부분

> `<form action="URL" method="전송방법" />` 이런식으로

* tip : 인풋할때 name을 실무에서 굳이 넣어줄필요없음(개발자가 할 부분) / 넣으려면 빈값으로 name="" 이렇게


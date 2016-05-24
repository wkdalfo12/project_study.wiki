### 페이지와 페이지를 이동하는 - 링크(a태그 사용-엔커라고도함)

* `<a href="">네이버이동</a>` 링크가 걸려있지 않을때는 웹으로 보면 글자가 보라색
* `<a href="http://www.naver.com">네이버이동</a>` 링크가 걸려있을때 웹으로 보면 글자가 파란색 

***tip : 내사이트는 유지하면서 새창이 뜨게 하려면***

> 타겟 사용 target="_blank"

> 예시) `<a href="http://www.naver.com" target="_blank">네이버이동</a>`

**글에 마우스 올리면 밑에 미리보기 글자가 보이는법 (이미지를 뒷받침해주는 설명이 없을때)**

> title="네이버이동"

> 예시) `<a href="http://www.naver.com" target="_blank" title="네이버이동">네이버이동</a>`

**이미지에 페이지연결하는 링크 걸수도있음!**

> 예시) 
````<body>
        <a href="http://www.naver.com">
      <img src="../../images/img1.jpg" alt="" width="100"/>
      </a>
</body>
a태그안에 img src 태그 넣어주면 이미지클릭했을때 연결된 주소로 이동 가능


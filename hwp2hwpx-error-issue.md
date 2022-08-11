## hwp2hwpx api issue

1. 한/글은 api를 활용해 한/글을 자동화 할 수 있게 하는 OpenAPI를 제공하고 있고  
**javascript**와 **C++** 언어로 api를 지원하고 있었음  
2. 한/글 api는 Action기반의 api로 ActiveX가 필요함
3. ActiveX는 Internet Explorer에서만 작동하기 때문에 22년 6월 browser지원이 종료된 관계로 api를 사용 할 수 없음
4. **따라서 대안으로 웹 한글 기안기 api를 대체로 사용하게 되었음**

[한글 컨트롤 api](https://www.hancom.com/board/devdataView.do?board_seq=47&artcl_seq=4062&pageInfo.page=1&search_text=)

## 웹 한글 기안기 API
웹 한글 기안기는 기존 ActiveX 한글 컨트롤 API와 유사 하지만 ActiveX를 사용하지 않는다는 것에 큰 차이가 있음  
다만  웹 한글 기안기의 경우 별도의 한글 서버가 필요하고 local환경에서는 작동하지 않기 때문에 한글과 컴퓨터 or 행안부와 협의가 필요함  

[웹 한글 기안기 API 예제](https://www.hancom.com/webhwp/index.html?gnb0=25&gnb1=81)

웹 한글 기안기에서 아래와 같은 명령어로 확장자를 바꿀 수 있음  

<img width="390" alt="image" src="https://user-images.githubusercontent.com/90737305/184051324-cf176cf6-a5e4-42fe-be99-f7c48755311c.png">
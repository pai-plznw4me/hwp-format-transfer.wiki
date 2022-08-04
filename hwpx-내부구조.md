### hwpx architecture
<img width="881" alt="image" src="https://user-images.githubusercontent.com/90737305/182837208-f85f7367-6b94-4c4f-b436-0c64c5becbf6.png">
<br></br>


### 3개 file Description  

|   filename   | Description                                                  |
| :----------: | ------------------------------------------------------------ |
|   mimetype   | \- OCF 스펙에 따라\, MIME 타입을 기술하는 파일<br />- HWPX는 `application/hwp+zip` 라고 기술 |
| version.xml  | \- 이 HWPX 문서 파일을 저장한 워드프로세서의 정보 기술<br/>\- OWPML 형식 버전 정보 기술<br/>\- HWPX 파일을 읽고 화면에 렌더링하는 뷰어 개발 시,<br/>이 버전에 따라 처리해야 하는 로직이 달라질 수 있음 |
| settings.xml | \- 한/글 프로그램에서 사용하는 사용자 설정 값을 저장<br/>(예시) 마지막으로 커서가 있었던 위치 값 등 |


<br></br>
### 5개 folder의 Description

| filename | Description                                                  |
| :------: | ------------------------------------------------------------ |
| META-INF | \- manifest.xml, container.xml, container.rdf 파일<br/>\- ZIP 파일에 적재되어 있는 파일 목록 정보를 지님 (OCF 스펙) |
| Contents | \- 문서의 실제 콘텐츠 데이터를 담은 XML 파일을 담는 폴더<br/>\- content.hpf, header.xml, section0.xml 등의 파일 |
| BinData  | \- 문서에 삽입된 바이너리 파일(예: 이미지 파일 등)을 보관    |
| Preview  | \- 문서의 형태를 미리 확인할 수 있는 이미지 파일(PrvImage.png)<br/>\- 순수 텍스트만 추출해둔(PrvText.txt) 파일 |
| Scripts  | \- 문서에서 사용되는 매크로 스크립트 보관<br/>(예시) default.js 등의 파일 |


<br></br>
### content.hpf

문서 관계들을 정립하는 file

문서에 대한 메타 정보나 문서에 대한 정보 기술, image나 xml파일의 내부 **path**가 저장


<br></br>
### header.xml

웹 페이지에서 css의 역할

fontfaces , borderfills , charProperties , tableProperties , numberings, paraProperties, styles, ... 등 여러가지 style에 대한 정보 저장

<br></br>
### section0.xml

웹페이지에서 html의 역할 보통 section0하나이지만 한/글 구역 나누기 기능을 사용할시 여러개의 section파일로 나뉠 수 있음
<br></br>
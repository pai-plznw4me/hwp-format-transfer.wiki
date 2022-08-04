### hwp to hwpx

1. hwp파일을 열고 [파일] 탭에서 다른 이름으로 저장하기 선택

<img width="420" alt="image" src="https://user-images.githubusercontent.com/90737305/182837130-008fa6be-f7df-4128-bd71-fa70c7bc9510.png">

<br></br>
2. [파일형식] 옵션에서 한글 표준 문서(*.hwpx)로 변경

<img width="420" alt="image" src="https://user-images.githubusercontent.com/90737305/182837162-ffb7ab82-ffc6-4d61-8661-a4720c1f2d6c.png">
<br></br>

3. 변경된 hwpx파일 확장자를 zip으로 변경(압축하는게 아니라 확장자만 변경 해야함)

<img width="320" alt="image" src="https://user-images.githubusercontent.com/90737305/182837187-9df3072f-2fcb-4e01-a844-09e6cbad866d.png">
<br></br>

4. 압축을 풀면 4개의 폴더와 3개의 file이 나옴

<img width="881" alt="image" src="https://user-images.githubusercontent.com/90737305/182837208-f85f7367-6b94-4c4f-b436-0c64c5becbf6.png">
<br></br>

폴더 내부의 file은 아래와 같이 이뤄져있음
<img width="412" alt="image" src="https://user-images.githubusercontent.com/90737305/182837230-02f4f3b7-afcb-4017-851e-5f23c0e774d0.png">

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
## section0.xml 구성도

한개의 section.xml파일은 큰 \<hs:sec>안에 모든 tag들이 들어가 있음

hwpx파일에는 페이지 구간을 나누는 기능이 별도로 없고

문단역할을 하는 즉 \<hp:p>태그가 순차적으로 나열되며 페이지는 자동적으로 한/글 파일 내부에서 끊어지게 되어있음

<img width="673" alt="image" src="https://user-images.githubusercontent.com/90737305/182837247-d152df9a-3d3c-4210-a047-a3e96be49722.png">


<br></br>
## \<hp:p> 태그

hwpx file에서 가장 핵심이 되는 태그

<img width="778" alt="image" src="https://user-images.githubusercontent.com/90737305/182845337-b5fff600-31b6-454c-a40d-9160adcb47a3.png">

위와 같이 \<hp:p>태그는 한줄의 글이 순차적으로 쌓이는 구조로 hwpx파일이 이뤄지게 된다.

아래와 같은 구성으로 \<hp:t>태그가 하나의 단위를 이루며 \<hp:t>태그가 모여 하나의 묶음 단위인 \<hp:run>으로 묶여지고

\<hp:run>태그가 모여 하나의 \<hp:p>태그로 구성되게 된다.

<img width="899" alt="image" src="https://user-images.githubusercontent.com/90737305/182845092-5acf1622-fb9d-4884-b744-0b6b68ad980e.png">




<br></br>
## img xml 구성도

image xml 구성은 아래와 같이 이뤄져있으며 

\<hp:p>노드 하위에 \<hp:run> 노드 아래 \<hp:pic>형태로 이뤄져 있음

<img width="700" alt="image" src="https://user-images.githubusercontent.com/90737305/182843017-56d447ea-02c7-49e0-8974-c6a19d4c2762.png">


<br></br>
## table xml구성도

단어나 문장들은 하나의\<hp:p>로 묶이고 \<hp:tc>태그가 table에서 하나의 cell로 구성된다 \<hp:tc> 태그들은 하나의 \<hp:tr>태그로 묶이며  \<hp:tc>태그는 왼쪽에서 오른쪽으로 위에서 아래순으로 순차적으로 쌓이는 구조로 이뤄지게 된다.

<img width="750" alt="image" src="https://user-images.githubusercontent.com/90737305/182843751-cb90ef64-bcce-4e02-aea9-9e23624efbb9.png">


<br></br>
## Header xml 구성도

header xml의 가장 핵심이 되는 부분은 \<hh:refList>내부에 들어가 있다.

아래와 같이 7개의 특성에 따라 태그가 나뉘며 tag개수에 따라 itemCnt로 count되게 된다. 

만약 hwpx파일을 구성할시에 itemCnt가 틀리지 않도록 조심하자 

<img width="650" alt="image" src="https://user-images.githubusercontent.com/90737305/182847365-577157f0-c66b-49df-b774-1bb08caef16f.png">

각 tag들은 고유한 ID값을 가지며 section.xml에서 IDRef라는 int값으로 참조된다.

<br></br>
## Reference

https://meetup.toast.com/posts/311
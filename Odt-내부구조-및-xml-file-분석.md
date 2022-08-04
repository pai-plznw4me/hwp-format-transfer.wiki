# odt 구성도

아래와 같이 2개의 폴더와 4가지 xml파일로 구성

<img width="698" alt="image" src="https://user-images.githubusercontent.com/90737305/182863468-43bd8318-46dc-49d9-a7d8-18486c79e7d2.png">
<br></br>

|filename | Description |
| --- | --- |
| manifest.xml | 모든 소스의 path를 설정하고 관리하는 file |
| content.xml | html과 비슷한 느낌의 file |
| media | image같은 파일들은 저장하는 folder |
| meta.xml | odt file에 대한 meta data 정보 저장 ex) 생성날짜 , 문단수, 단어수 |
| settings.xml | 문서에 대한 config file setting |
| styles.xml | css와 비슷한 느낌의 file |

<br></br>

### 1. styles.xml

4가지 tag가 주된 구성 요소

<img width="525" alt="image" src="https://user-images.githubusercontent.com/90737305/182863494-b0a24df0-7182-413f-b38c-1bd1a8dfc65c.png">
<br></br>

| Tag name | Description |
| --- | --- |
| font-face-decls | 글꼴 설정 |
| styles | 문서 또는 특정부분에 대한 style 지정 |
| automatic-styles | header-style이나 page-layout 같은 Documentation단위의 서식 지정 |
| master-styles | style에 대한 namespace지정|

<br></br>
### 2. content.xml
3가지 tag가 주된 구성요소

<img width="475" alt="image" src="https://user-images.githubusercontent.com/90737305/182863528-2ac870f1-5742-4018-8538-05ef0d0d729a.png">
<br></br>

| Tag name | Description |
| --- | --- |
| font-face-decls | 글꼴 설정 |
| automatic-styles | text,  table , paragraph … , 에 대한 style 지정 |
| body | 전체 render할수있는 글들이랑 틀이 들어감 |

<br></br>

# xml 코드 분석
### 1. p 태그
odt파일 역시 p태그
draw:frame태그가 부모태그로 감싸지는 모습을 하고 있음
한줄의 문장은 하나의 p태그로 감싸지고 단어별로 끊어서 span태그로 저장됨

<img width="684" alt="image" src="https://user-images.githubusercontent.com/90737305/182863649-1efb62e5-6454-4148-8d9d-473a318b161e.png">
<img width="705" alt="image" src="https://user-images.githubusercontent.com/90737305/182863681-326a6d53-bed4-4e80-b6ad-b7bb3ca26fde.png">
<br></br>

text:style-name:P* ⇒ 여백 , 높이 너비 , 설정

text:style-name:T* ⇒ font크기 , 색 , 글꼴 설정

<br></br>
<br></br>


### 2. img xml 구성도

<img width="100" alt="image" src="https://user-images.githubusercontent.com/90737305/182863583-10a8f499-e825-4eae-b6a9-1517c2592509.png">

image는 아래의 highlight부분에서 Imagefolder를 참조하여 불러옴

<img width="701" alt="image" src="https://user-images.githubusercontent.com/90737305/182863611-899f1716-2a8b-4469-9788-d01433c3f887.png">
<br></br>

### 3. tbl xml 구성도
표는 table:table태그로 구성
column과 row로 나뉨  
각 cell은 table-cell tag에 저장

<img width="695" alt="image" src="https://user-images.githubusercontent.com/90737305/182863719-4a61cd4f-3760-4075-8d19-806b775e8338.png">
<img width="704" alt="image" src="https://user-images.githubusercontent.com/90737305/182863784-bd2e34a0-06d3-4200-8893-09fadffb5453.png">

<br></br>
## Reference
[HWP to ODT](https://cloudconvert.com/hwp-to-odt)
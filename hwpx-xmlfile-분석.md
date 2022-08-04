## section0.xml 구성도

한개의 section.xml파일은 큰 \<hs:sec>안에 모든 tag들이 들어가 있음

hwpx파일에는 페이지 구간을 나누는 기능이 별도로 없고

문단역할을 하는 즉 \<hp:p>태그가 순차적으로 나열되며 페이지는 자동적으로 한/글 파일 내부에서 끊어지게 되어있음

<img width="673" alt="image" src="https://user-images.githubusercontent.com/90737305/182837247-d152df9a-3d3c-4210-a047-a3e96be49722.png">


<br></br>
## p 태그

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
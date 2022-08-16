
### cloudconvert api Description
cloud convert는 온라인 변환기이며, 거의 모든 형식의 문서 변환을 지원해 준다.

### cloudconvert의 파일 변환 방식

1. local에서 원하는 파일을 cloudconvert server에 전송
2. server에서 변환과정이 진행
3. url을 통한 다운로드 진행

convert api는 아래와 같이 1, 2, 3 과정을 하나의 Job으로 묶어서 진행 된다.

<img width="324" alt="image" src="https://user-images.githubusercontent.com/90737305/184048787-504b3bd0-c520-418a-872e-75273f1fc64d.png">

### 비용 청구 방식
<img width="500" alt="image" src="https://user-images.githubusercontent.com/90737305/184048426-edc2693e-0c33-4f84-9744-6b3dec2ca981.png">

cloudconvert는 위와 같은 방식으로 하루에 25분정도 무료로 사용 가능하며 그 이외의 전환 비용은 지불해야 한다.  
지불비용은 파일 개수당 부과되는 것이 아닌 사용시간별로 부여되게 된다.

## api 사용법

아래 그림처럼 cloudconvert 맨 처음에 configure method를 통해 api_key를 할당하면 사용 가능하다.

![image](https://user-images.githubusercontent.com/90737305/184049376-369a89aa-e809-4a24-9af8-ef2e41004ee1.png)

api 세부 사항은 아래 링크에  들어가면 볼 수 있고  
[cloudconvert api documentation](https://cloudconvert.com/api/v2)

api key 발급은 아래 링크를 들어가면 받을 수 있다

<img width="300" alt="image" src="https://user-images.githubusercontent.com/90737305/184049237-2f13c97c-2f91-44bd-a6a9-df999f0769b9.png">  

[api 발급](https://cloudconvert.com/dashboard/api/v2/keys)  


## code 실행
###
config.json
```
{
  "ip_address" : "218.48.227.56" ,
  "api_key" : "eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiJ9.eyJhdWQiOiIxIiwianRpIjoiZmUxMWY0MThiMGRmODNkZTVmN2JiYzUxOTJjMTZjODc5NjQ3MDA1MjI5MzFjMzhiYTZmMzhiMjkyNTRlZTM0ZjYyMDMwZmZhYTU0NGNmYTQiLCJpYXQiOjE2NjAxNzg0NTguNTY2MTQ2LCJuYmYiOjE2NjAxNzg0NTguNTY2MTQ3LCJleHAiOjQ4MTU4NTIwNTguNTU0MTc0LCJzdWIiOiI1OTIyMjUyMyIsInNjb3BlcyI6WyJ1c2VyLnJlYWQiLCJ1c2VyLndyaXRlIiwidGFzay5yZWFkIiwidGFzay53cml0ZSIsIndlYmhvb2sucmVhZCIsIndlYmhvb2sud3JpdGUiLCJwcmVzZXQucmVhZCIsInByZXNldC53cml0ZSJdfQ.Zf313TeL6a-ovqYgUcJisYamYdwEcLAAG3DnE0_p9fEmCXzVoFuZdHe14s_oBpZdKJ68XL_OlyS5-l6HJFmjWbwVZLfojcAjlcgEWV6WLbmt8antoU5BuLa7TVQOLwBOGIm0vQ5eTPkQJz1WoeKULKxOsNFsTs4HkBuzrZxPzuVImuem4vLrXv-ZvWbwE0BrU-QNXQssRmSXz_RZG6py9RZBS_RexzVhzkhqolmT0ts97SwuSyEEdqOSYbKDd6Af3v16_xQFY5CSu-F1nn-hP-c1eiTHZshZwvcXnWN3FkzpC1OHqYOP5bXJcH6475Bdja6wruHNAAV6IsWdTtmPbiSMi8rVGxmSTfW_sBmnZTlj4C1_KTMVujZPoWVZzZj7NkFd0ZKvq1QywWrD2uZtN6_tSjoCmrZPe5GQyF-TJyo5f3dMJXvMuK68CrbGuZEr-V9WUzcqQGnbDfcaYcAvKbrucz-nxIl5R3B2fpOEUjt2WZoJInGEUPOFRcIjXHjgVQ0RrTkIDQyB5SbIw8LXwo6CzBorgR-JYmuyt--y7eQyqei-0b8s5CoQ1ic5kqY7gfWBCsmuirzBG_o48GTS8SGsD_ap_2gsWnY9sAOhUBv-jSZt06FPiXx56-gfasTcMdAO8fanzZng7bUW_R7zR4U9vqfBN16-Gd03x0FmZT0"
}
```
아래  링크를 통해 config file에 api key와 ip주소를 추가하고  실행 시키면 hwp변환이 가능하다.  

```
git clone https://github.com/pythonzz0622/hwp2odt.git

# cloudconvert server에 dataset을 url로 넘겨주기 위한 flask server실행
python source/server.py

# file 변환 코드 hwp to odt 
python source/hwp2odt.py --file_name="test.hwp" --output_dir="output" 
```
https://github.com/pythonzz0622/hwp2odt

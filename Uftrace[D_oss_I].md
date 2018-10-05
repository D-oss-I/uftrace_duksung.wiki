---
# Git/Github PR로 이름쓰기 실습
### ■ Git으로하는 첫 PR하는 과정 ٩(•᎑•)✦
1. D-oss-I를 fork한 후, 해당 레퍼지토리의 내 계정에 들어간다.
2. 내 URL을 git clone한다. ` git clone https://github.com/Simhyunjeong16/uftrace_duksung.git `
3. `cd uftrace_duksung`
4. `notepad README`를 열어서 수정한다.
5. `cat README`로 README가 잘 수정되었는지 확인한다.
6. `git add README`
      * add : 커밋할 목록을 추가한다.

7. `git commit -sm "write my name"`
      * commit : 커밋을 만든다.
8. `git push origin master`
      * push : 현재까지 커밋을 github에 넣는다.
      * push 후 D-oss-I의 자신의 계정으로 들어가 PR을 한다.-> 그리고 관리자가 merge를 해준다.
- git init : 처음 organization을 만든 사람이 해당 폴더를 초기화 하기 위해 git init을 사용합니다. <br />git clone을 한 사람은 다운받은 폴더 안에 이미 .git폴더가 존재 하므로 git init을 하지 않아도 된다.
### ■ rebase을 쓰는이유와 방법 포함 ٩( 'ω' )و
 쉽게 말하자면, rebase는 base를 갱신하는 거에만 초점을 맞춰서 한다.<br/>
rebase는 다른 사람이랑 협업을 할때 주로 자주 접할 수 있는 상황이다. <br/>
내가 push를 했는데 다른 사람이 먼저 push를 해 base가 바뀐 상황이기 때문에 <br/>
**자신의 commit을 rewind하고 -> base를 교체하고 -> 바뀐 base위에 내 commit을 올린다.**
<br/>

rebase를 위해서 upstream을 등록한다.<br/>
` git remote add upstream https://github.com/D-oss-I/uftrace_duksung.git `
<br/>
` $ notepad README`<br/>
`$ git add README`<br/>
`$ git commit -sm "Rebase : shj"`<br/>
`$ git push origin master`<br/>
  자신의 계정에 들어가서 PR를 날린다. 해당 PR이 회색이 된 것을 볼 수 있다.<br/>

![](https://blogfiles.pstatic.net/MjAxODEwMDVfMjAz/MDAxNTM4NzM3OTU0NDQ2.JDECPDUlwEL6-_Fu7tMuQzejj8Z6nvP_kZF11GmrzcAg.qLv8SVKUfcPV4r3F38Xq6t3BCUOKf_3YERDCwDgEud0g.PNG.shj2369/a.png)


` $ git fetch upstream master`<br/>
`$ git rebase upstream/master`<br/>

![](https://postfiles.pstatic.net/MjAxODEwMDVfMTA5/MDAxNTM4NzM1Njk0MzIx.BsnLxexaE1Bzo1-UpqNE6GA6VWZacpp569nRkFx5IaQg.v4oSLV4fVuYJZvgVBFeg3Sfljl0my98CRS0ahUfc9zcg.PNG.shj2369/KakaoTalk_20181005_141421574.png?type=w966)

오류가 뜬 것을 보고나서 ` notepad README` 를 해서 README 파일열어서 충돌때문에 생긴
====이런거나 >>> 이런거 지워준다.<br/>
` $ git rebase --continue`<br/>
- git status를 확인해보면 add가 안된것이 확인된다. 그래서 `git add README`<br/>
` $ git rebase --continue`<br/>
`$ git push origin master --force`  <br/>
- `--force` : 강제로 push 해주는것<br/>
- 다른 사람들과 협업 시 에는 주의해서 사용해야함.<br/>


![](https://postfiles.pstatic.net/MjAxODEwMDVfMTUy/MDAxNTM4NzM1Njk0MzI5.d0z7z46Rg4h4tD7gUZlNC-aAtOuJajYM6cmd5D3if0sg.fKae0kcXi5QCcGD1u07jg_ScCFeCzqChw27HfBrAXzEg.PNG.shj2369/KakaoTalk_20181005_142912359.png?type=w966)
- 해당 PR이 회색에서 초록색으로 변한 것을 보게 된다.	<br/>

![](https://postfiles.pstatic.net/MjAxODEwMDVfMjg1/MDAxNTM4NzM4NzMwMjc1.ZLJ353oV1YYoWzWpnRQdYssCTwOa9_t4YpK78_OBlI8g.p-z83falrpxDtfBMk4e87DYLC6VPi0pnFl0Cl8yNY3Ug.PNG.shj2369/b.png?type=w966)

- `rebase -i `:되감기에 특화되있다. -> 자기가 원하는 특정 ommit을 수정하고 싶을 때 사용한다.<br/>
### ■ troubleshooting 사례 (ง •̀_•́) ง <br/>
- 오류1 <br />

![](https://blogfiles.pstatic.net/MjAxODEwMDVfMTk4/MDAxNTM4NzM1Njk0NjE2.IuqLDWwb4MTu-kLoFFgzjP7foCdE09JZnoaryTLjQMgg.pArtx0WYsdMWtab_yHcBimf7u9n6dA2kNIi0p6Lldp0g.PNG.shj2369/KakaoTalk_20181005_182336822.png)

해결방법 <br />
branch를 새로 만든다. <br />
master 브랜치에서 작업을 하다가 작업을 되돌리기에는 너무 힘들지만 다른 브랜치를 만들어서 사용하면 master를 건드리지 않기 때문에 원래 코드의 내용이 손상되지 않는다.  <br />
- 오류2. <br />
> DS@A9 MINGW64 ~/git-training-1/pull_reqeust_test/hj <br />
> $ git rebase --abort <br />
> fatal: Unable to read current working directory: No such file or directory <br />
> fatal: Unable to read current working directory: No such file or directory <br />

->  새로운 폴더를 만드는 commit을 날리고 rebase를 하면, 사용자가 그 새로운 폴더 안에서 git rebase upstream/master를 한다면 새로운 폴더 안에 있는 사용자 때문에 되감기가 불가능해서 오류가 생긴다.  <br />
해결 방법 <br /> 
cd .. 으로 상위폴더로 올라가서 '$git rebase --abort ' 로 rebase를 취소하고 <br />
`git rebase upstream/master` 를 해준다 <br />
- 오류 3 <br />
.git파일이 들어있는 폴더 안에서 clone을 해 또 .git파일이 생성 되면 안된다.  <br />
해결방법 <br />
.git이 들어있는 폴더를 이동해줬다.  <br />


---

# uftrace 프로젝트 소개


### ■ uftrace 란?

한 마디로 정의하자면 user 함수+라이브러리+ kernel 함수를 한 번에 볼 수 있는 오픈 소스 프로젝트이다.<br />
곳곳에다 printf를 찍지 않아도 되기 때문에 코드를 수정하지 않아도 된다는 강점을 가진다.<br />
system, library, function을 따로 따로 tracing 가능하다.<br />
- strace -> system tracing<br />
- ltrace -> library tracing<br />
- ftrace -> function tracing<br />


### ■ virtualbox + ubuntu server 세팅법<br />

//사진추가


### ■ uftrace 설치방법<br />

```
$ sudo apt-get install build-essential git libelf-dev pkg-config
$ sudo apt-get update && sudo apt-get -y upgrade
$ mkdir git && cd git
$ git clone https://github.com/namhyung/uftrace.git
$ cd uftrace
$ sudo make install
$ cd tests && gcc -pg s-abc.c && uftrace ./a.out && cat s-abc.c

- make install 안했을 경우
    $ cd tests && gcc -pg s-abc.c && ../uftrace ./a.out && cat s-abc.c
```  

![](https://blogfiles.pstatic.net/MjAxODEwMDVfMjY0/MDAxNTM4NzM1Njk0NjY5.JBPb0KcLHENKrjqdkV6C6p6SqHizuX2pO-4rhg5s3gAg.6DbC5-zr01r1O8lnTbyZCLnjTqQZnvOaOQ10gex5jI0g.PNG.shj2369/KakaoTalk_20181005_191930261.png)

![](https://blogfiles.pstatic.net/MjAxODEwMDVfOTYg/MDAxNTM4NzM1Njk0NzE1.qs39CXwV-NTL07ibzMPReYlOGRULT-cO20l-W-sdHmkg.ySP6eXROs33XxLaao_bm2b-aniHSNd5-9lZHF9pFOp4g.PNG.shj2369/KakaoTalk_20181005_192005812.png)

### ■ uftrace 사용법<br />
`uftrace live`<br />
가장 기본 명령이다.<br />
시간과 함수를 출력한다.<br />

`uftrace replay`<br />
 호출되는 함수와 걸리는 시간을 한줄씩 볼 수 있다. <br />
 -D : depth 
 
`uftrace report`
 total time, self time ,function time 순으로 간단히 나타내준다.

`uftrace gragh`
 특정함수에 대해 그래프로 상세히 알려준다.

`uftrace info`
  uftrace 시스템의 정보를 한 눈에 알아 볼 수 있다.<br />



---

# uftrace osseu17 실습 설명<br />

### ■ uftrace.data.nmap_nmap.org<br />

`$uftrace info`<br />
 uftrace 시스템의 정보를 한 눈에 알아 볼 수 있다.<br />

![](https://blogfiles.pstatic.net/MjAxODEwMDVfODcg/MDAxNTM4NzM1Njk0Nzg3.qamEP7_CXcpRPpQoqsmwn1e9NdxwHEu6RyjNz4QHvF4g.SKy1M2XSg7GE0lym5KzaG4iq9hiWAjPW2ZV4AvCd02cg.PNG.shj2369/KakaoTalk_20181005_192016548.png)

`$ uftrace replay`<br />
 호출되는 함수와 걸리는 시간을 한줄씩 볼 수 있다. <br />
 그러나 간단한 코드는 괜찮지만 긴 코드는 가독성이 굉장히 떨어진다.<br />

![](https://blogfiles.pstatic.net/MjAxODEwMDVfMTgz/MDAxNTM4NzM1Njk0OTU5.XpUW-jm9Pjk01MxzsFwDPAkLBK-jbbO6eJLX2IbXb34g.r8aDehXv7Zkw421mw8kJt_ST00n69tdit9UwwuIt4Z4g.PNG.shj2369/KakaoTalk_20181005_192050146.png)

`$ uftrace replay -D 3 -F main`<br />
 main함수부터 depth가 3인 것들을 필터링해서 보여준다.<br />
 내가 원하는 것만 볼 수 있다는 uftrace의 장점을 잘 보여준다.<br />

![](https://blogfiles.pstatic.net/MjAxODEwMDVfMTAz/MDAxNTM4NzM1Njk0OTc5.5jIx9CeR9epr54hIHWkyjYRnKf0wdZdADwSNp_7vSa8g.sZ2g0dDf0p9jloeBKP5saw7EGgdfTsRjhmzGGvRXP0cg.PNG.shj2369/KakaoTalk_20181005_192249114.png)

`$ uftrace report `<br />
 Total time에 따라 긴 순서대로 출력해준다.
 그 함수가 몇 번 call되었는지 출력해주기 때문에 replay보다 훨씬 가독성이 좋다.
 self time은 온전히 이 함수만 수행된 시간이다.(하지만 waiting time도 포함되어있다.)

![](https://blogfiles.pstatic.net/MjAxODEwMDVfNzUg/MDAxNTM4NzM1Njk1MDEy.vYC1btGkJXrcSsdHIeAWHufGWpJAVaysq4nNaOlnGK4g.2KkbB27wA92TMqAE45PLj7oFVYyjFPSNvaCmMPjwbmEg.PNG.shj2369/KakaoTalk_20181005_192336195.png)

`$ uftrace report -s self`<br />
 -s self를 해주면 waiting time을 없애주기 때문에 정확한 그 함수가 수행된 시간을 알 수 있다.
 이렇게 봤더니 길게 수행된 함수 중에서 ultra_scan이 눈에 띈다.

![](https://blogfiles.pstatic.net/MjAxODEwMDVfNjkg/MDAxNTM4NzM1Njk1MDI1.KIIQB8EVLgzWX91TjIGIAfkvnSVt2a1e1VPtoXFPjl0g.3TJWnClnzQ2JfLBAluKIvL8swXYiBxFnBAyhjWjDLL4g.PNG.shj2369/KakaoTalk_20181005_192400310.png)

`$ uftrace graph ultra_scan`<br />
 그렇기 때문에 ultra_scan에 대해 더 자세히 그래프로 확인한다.

![](https://blogfiles.pstatic.net/MjAxODEwMDVfMTE4/MDAxNTM4NzM1Njk1MDQx.4uLGjk2PVJZ2G1KSkwONf789NSuYMQxwSbWzUi-XVu4g.1iiQ7dlqewwkwsPGJL7OBZzNMvuFQSt3JV-jC32ZCfUg.PNG.shj2369/KakaoTalk_20181005_192430983.png)

### ■ uftrace.data.nmap_args

`$ uftrace replay -F sendConnectScanProbe -D 1 -A sendConnectScanProbe@arg3`<br />
 포트를 찾을 때, 우리가 많이 사용하는 포트부터 찾는 것을 한 눈에 확인할 수 있다.
![](https://blogfiles.pstatic.net/MjAxODEwMDVfMTUw/MDAxNTM4NzM1Njk1MjE4.HBShLdxK0JmTB8qral_tI_kVDNw281bkurMc66scDgkg.dnYWNzxMhEG2gcrfFYvNWQbhU46Hw_zkMRDn_IV50EMg.PNG.shj2369/KakaoTalk_20181005_192501496.png)

### ■ Chrome 실습

chrome://tracing
chrome에서 지원하는 tracing을 통해 json 파일을 Load 해봤습니다.

![](https://blogfiles.pstatic.net/MjAxODEwMDVfNDMg/MDAxNTM4NzM1Njk0Njgz.W7JrHzMaNxfjvAu5WOCnIOV0B_m_scYgKVzPfwTrBI8g.-34Mf-7nfSv_DIi_eXhj1-8IiTq3Ay_e5F13zWATr00g.PNG.shj2369/KakaoTalk_20181005_191656987.png)

![](https://blogfiles.pstatic.net/MjAxODEwMDVfNzMg/MDAxNTM4NzM1Njk0NzEy.ApRMhA7jKr0ZmwJmDpYUZqzV__Uu79k0qM4wFqa_9jUg.Jgi5nbS51Yvz_wZuIOd1c_Zp7r6HMlm_hCAgbiMk76og.PNG.shj2369/KakaoTalk_20181005_191930926.png)
---
##  ๑^ᴗ^๑ 짧은 소감문 ๑^ᴗ^๑

찾아가는 공개 SW 체험캠프 중 uftrace라는 주제를 신청해서 강의를 들었습니다.
Git, Rebase에 대한 반복적인 연습 덕분에 협업과정의 중요성에 대해 다시 한번 깨닫게 되었습니다.
uftrace를 처음 접했을 때는 너무 낯설었었지만, 강의를 듣다보니 조금씩 이해가 갔습니다.
그리고 함수를 하나씩 실행해보며 거슬러 올라간다는 점이 무척 재밌었습니다.
오늘 강의 정말 감사합니다 :>
---
---
# 1.Git/Github PR로 이름쓰기 실습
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
  자신의 계정에 들어가서 PR를 날린다. 해당 PR이 회색이 된 것을 볼 수 있다.//사진추가<br/>
` $ git fetch upstream master`<br/>
`$ git rebase upstream/master`<br/>
//사진추가
오류가 뜬 것을 보고나서 ` notepad README` 를 해서 README 파일열어서 충돌때문에 생긴
====이런거나 >>> 이런거 지워준다.<br/>
` $ git rebase --continue`<br/>
 	*  git status를 확인해보면 add가 안된것이 확인된다. 그래서 `git add README`<br/>
` $ git rebase --continue`<br/>
`$ git push origin master --force`  <br/>
	*  `git push origin master --force `<br/>
	    `--force` : 강제로 push 해주는것<br/>
	    *다른 사람들과 협업 시 에는 주의해서 사용해야함.<br/>
해당 PR이 회색에서 초록색으로 변한 것을 보게 된다.	<br/>
- `rebase -i `:되감기에 특화되있다. -> 자기가 원하는 특정 ommit을 수정하고 싶을 때 사용한다.<br/>
### ■ troubleshooting 사례 <br/>
branch 만들기(master 브랜치에서 작업을 하다가 작업을 되돌리기에는 너무 힘들지만 다른 브랜치를 만들어서 사용하면 master를 건드리지 않기 때문에 원래 코드의 내용이 손상되지 않는다.



-실습과정설명 글 및 후기(소감)
(Push하는방법, Pull Request 방법, rebase을 쓰는이유와 방법 포함)
-troubleshooting 사례 설명 (문제해결사례)
(다양한 문제상황들 써주시면 더 좋습니다!)


---


# uftrace 프로젝트 소개

-uftrace 란?

-virtualbox + ubuntu server 세팅법

-uftrace 설치방법
우분투 깔았을 때 처음에 깔아야 하는 것!

sudo apt-get install build-essential git libelf-dev pkg-config
sudo apt-get update && sudo apt-get -y upgrade
mkdir git && cd git
git clone https://github.com/namhyung/uftrace.git
--
sudo make install
cd tests && gcc -pg s-abc.c && uftrace ./a.out && cat s-abc.c
cd tests && gcc -pg s-abc.c && ../uftrace ./a.out && cat s-abc.c
-uftrace 사용법









3)uftrace osseu17 실습 설명(몇개case)

github.com/taeung/uftrace-osseu17

접속하고 받을수있는 example중에서

몇개 선택해서 설명해주는 글 작성






# h
## 후기
### 소감문
`pp`
```c
#include<stdio.h>
```
```py
print("hello")
```

![](https://blogfiles.pstatic.net/MjAxODEwMDVfMTU1/MDAxNTM4NzIxNTcwMjM0.WmTF_NlSzlLZqMDlnzDfojoYFkWspWUzgYsuvHX73wEg.DbEKlb5zx5WnvG-AEvmPu2F9AxJvG-Zc1at6X3eWehwg.PNG.shj2369/KakaoTalk_20181005_142329330.png)
## 1.Git/Github PR로 이름쓰기 실습

<Git clone을 하고나서 처음으로 PR하는 과정>

1. D-oss-I를 fork한다 해당 레퍼지토리의 내 계정에 들어간다.
2. 내것을 git clone한다.git clone https://github.com/Simhyunjeong16/uftrace_duksung.git
3. cd uftrace_duksung
4. notepad README를 열어서 수정한다.
5. cat README로 README가 잘 수정되었는지 확인한다.
6. git add README
      * add : 커밋할 목록을 추가한다.
7. git commit -sm "write my name"
      * commit : 커밋을 만든다.
8. git push origin master
      * push : 현재까지 커밋을 github에 넣는다.
9. 이따가 rebase를 위해서 upstream을 등록한다.
git remote add upstream https://github.com/D-oss-I/uftrace_duksung.git


<문제해결>
branch 만들기(master 브랜치에서 작업을 하다가 작업을 되돌리기에는 너무 힘들지만 다른 브랜치를 만들어서 사용하면 master를 건드리지 않기 때문에 원래 코드의 내용이 손상되지 않는다.

<rebase을 쓰는이유와 방법 포함>       

rebase는 base를 갱신하는 거에만 초점을 맞춰서 한다.
다른 사람이랑 작업을 할때 rebase상황 발생

rebase:
내가 커밋을 했는데, 누가 commit을 해서 base가 바껴있다.
그래서 내가 한 커밋을 빼고 베이스에 누군가올린 커밋을 올리고 
마지막으로 내 커밋을 올린다.


-실습과정설명 글 및 후기(소감)

(Push하는방법, Pull Request 방법, rebase을 쓰는이유와 방법 포함)

-troubleshooting 사례 설명 (문제해결사례)

(다양한 문제상황들 써주시면 더 좋습니다!)




2)uftrace 프로젝트 소개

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






## 1.Git/github PR로 이름적기 실습



- 현정
- 예은
   * (20161098)
 
## 2.Uftrace 프로젝트 소개



## 3.uftrace osseu17 실습에 대한 설명(몇가지 case선정해서)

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
## Goal 1 : 키 로깅 결과 서버로 전송

###1. clone arunpn123/keylogger (Master Branch)

![http://cfile25.uf.tistory.com/image/234C60355839958E0B23F3](http://cfile25.uf.tistory.com/image/234C60355839958E0B23F3)

- 커널 모듈 프로그래밍 방식으로 사용자가 입력한 key를 커널 로그로 출력

[https://github.com/Oss9935/-OSS-keylogger/commit/2efebb4f671af769910a360adc29570b6d01e71c](https://github.com/Oss9935/-OSS-keylogger/commit/2efebb4f671af769910a360adc29570b6d01e71c)


***


###2. Target : exe.c(Master Branch) //BBKim

[https://github.com/Oss9935/-OSS-keylogger/commit/8e2ed325a5c9041ba4bf22e990c47d8942237055](https://github.com/Oss9935/-OSS-keylogger/commit/8e2ed325a5c9041ba4bf22e990c47d8942237055)

- 커널 로그를 파일로 읽어 파일 사이즈와 파일 내용을 출력

`Github remote branch 생성해서 작업하려 했는데 깜박함.`


***


###3. 코드 분석 및 향후 계획 파일 등 기타 잡다한 파일 push  //BBKim

[https://github.com/Oss9935/-OSS-keylogger/commit/f8b4e95a328a81d615abb72f74cd386c551e2265](https://github.com/Oss9935/-OSS-keylogger/commit/f8b4e95a328a81d615abb72f74cd386c551e2265)

[https://github.com/Oss9935/-OSS-keylogger/commit/c93f9d5dd58737fd7b1ea1f20f77db05c05a1bb6](https://github.com/Oss9935/-OSS-keylogger/commit/c93f9d5dd58737fd7b1ea1f20f77db05c05a1bb6)

[https://github.com/Oss9935/-OSS-keylogger/commit/5417cb2709d94296b2f93b7988ca888f092f64c4](https://github.com/Oss9935/-OSS-keylogger/commit/5417cb2709d94296b2f93b7988ca888f092f64c4)



***

###4. Target : exe.c(Master Branch)  //BBKim

![http://cfile3.uf.tistory.com/image/235D8D42583999310A77A2](http://cfile3.uf.tistory.com/image/235D8D42583999310A77A2)

- 파일로 읽은 커널 로그를 소켓을 통해 전송하는 기능. (초기 버전)

[https://github.com/Oss9935/-OSS-keylogger/commit/d2aa891d66e02cddb3dd400b40b079b572be316f](https://github.com/Oss9935/-OSS-keylogger/commit/d2aa891d66e02cddb3dd400b40b079b572be316f)

***

###5. 서버 클라이언트 간 Protocol 제작 및 기타 파일 pull request => Merge  //Chungdk1993

![http://cfile7.uf.tistory.com/image/2644374658399A41076FE8](http://cfile7.uf.tistory.com/image/2644374658399A41076FE8)

[https://github.com/Oss9935/-OSS-keylogger/commit/68364cb144a1a91f4242ac6604f7207de4da4632](https://github.com/Oss9935/-OSS-keylogger/commit/68364cb144a1a91f4242ac6604f7207de4da4632)

- 서버 클라이언트 간 프로토콜 제작!!

***

###6. Serv : 동건이의 새로운 Branch!! (Serv branch) : server.c //chungdk1993

![http://cfile21.uf.tistory.com/image/2569CF4D58399E973678E8](http://cfile21.uf.tistory.com/image/2569CF4D58399E973678E8)

[https://github.com/Oss9935/-OSS-keylogger/commit/37f89ce0505042b2db3230f3270b6f0cc6a3b9ee](https://github.com/Oss9935/-OSS-keylogger/commit/37f89ce0505042b2db3230f3270b6f0cc6a3b9ee)

- 서버 프로그램 branch 생성


***

###7. Target : exe.c (send_log_client) // BBKim

![http://cfile10.uf.tistory.com/image/210DC84F5839A00733105E](http://cfile10.uf.tistory.com/image/210DC84F5839A00733105E)

[https://github.com/Oss9935/-OSS-keylogger/commit/07cc527e3a0dc2c2039bda2e7014aba5878ec0c9](https://github.com/Oss9935/-OSS-keylogger/commit/07cc527e3a0dc2c2039bda2e7014aba5878ec0c9)

- 클라이언트 개발을 위한 branch : send_log_client 생성

- 갱신된 프로토콜 이용하도록 클라이언트 프로그램 수정



***

###8. 동건 -> donggun branch를 통해 commit 과정을 거침. //chungdk1993
![stage8](http://cfile224.uf.daum.net/image/24097547583D59E31397D9)


***

###9. 리눅스 환경에서 같은 GitHub 계정을 갖고 -OSS-keylogger fork 및 clone. // chungdk1993
![stage9](http://cfile219.uf.daum.net/image/217CB147583D59E3140C3A)


***

###10. Oss9935의 master에 대한 지속적인 branch merge 및 commit // Oss9935, chungdk1993
![stage10](http://cfile220.uf.daum.net/image/2220DA47583D59E41AED3C)

***



***
# 향후 계획

##1. Proposal한 추가 기능 구현!

##2. 다른 방식의 키로거 구현

##3. 여러 키로거 동작 방식 분석을 통해 키로거 방지/탐지 프로그램 개발




***


##[Back to Home](https://github.com/Oss9935/-OSS-keylogger/wiki)

##NEXT : [키로거 대응 기술](https://github.com/Oss9935/-OSS-keylogger/wiki/%ED%82%A4%EB%A1%9C%EA%B1%B0-%EB%8C%80%EC%9D%91-%EA%B8%B0%EC%88%A0)
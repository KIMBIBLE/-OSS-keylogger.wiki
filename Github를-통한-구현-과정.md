## Goal 1 : 키 로깅 결과 서버로 전송

###1. clone arunpn123/keylogger (Master Branch)

![http://cfile25.uf.tistory.com/image/234C60355839958E0B23F3](http://cfile25.uf.tistory.com/image/234C60355839958E0B23F3)

- 커널 모듈 프로그래밍 방식으로 사용자가 입력한 key를 커널 로그로 출력

[https://github.com/Oss9935/-OSS-keylogger/commit/2efebb4f671af769910a360adc29570b6d01e71c](https://github.com/Oss9935/-OSS-keylogger/commit/2efebb4f671af769910a360adc29570b6d01e71c)


***


###2. Target : exe.c(Master Branch) 

[https://github.com/Oss9935/-OSS-keylogger/commit/8e2ed325a5c9041ba4bf22e990c47d8942237055](https://github.com/Oss9935/-OSS-keylogger/commit/8e2ed325a5c9041ba4bf22e990c47d8942237055)

- 커널 로그를 파일로 읽어 파일 사이즈와 파일 내용을 출력

`Github remote branch 생성해서 작업하려 했는데 깜박함.`


***


###3. 코드 분석 및 향후 계획 파일 등 기타 잡다한 파일 push

[https://github.com/Oss9935/-OSS-keylogger/commit/f8b4e95a328a81d615abb72f74cd386c551e2265](https://github.com/Oss9935/-OSS-keylogger/commit/f8b4e95a328a81d615abb72f74cd386c551e2265)

[https://github.com/Oss9935/-OSS-keylogger/commit/c93f9d5dd58737fd7b1ea1f20f77db05c05a1bb6](https://github.com/Oss9935/-OSS-keylogger/commit/c93f9d5dd58737fd7b1ea1f20f77db05c05a1bb6)

[https://github.com/Oss9935/-OSS-keylogger/commit/5417cb2709d94296b2f93b7988ca888f092f64c4](https://github.com/Oss9935/-OSS-keylogger/commit/5417cb2709d94296b2f93b7988ca888f092f64c4)



***

###4. Target : exe.c(Master Branch)

![http://cfile3.uf.tistory.com/image/235D8D42583999310A77A2](http://cfile3.uf.tistory.com/image/235D8D42583999310A77A2)

- 파일로 읽은 커널 로그를 소켓을 통해 전송하는 기능. (초기 버전)




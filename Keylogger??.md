# 부제 : 컴잘못 3복학생의 키로거 맛보기

![http://cfile30.uf.tistory.com/image/225AAF4952D7E9033D5DA2](http://cfile30.uf.tistory.com/image/225AAF4952D7E9033D5DA2)

[그림 출처 2] : [http://cfile30.uf.tistory.com/image/225AAF4952D7E9033D5DA2](http://cfile30.uf.tistory.com/image/225AAF4952D7E9033D5DA2) 

## Keylogger?

> ● 키보드를 통한 입력의 기록을 도청하는 장치.

> ● **소프트웨어 방식**과 하드웨어 방식 모두 존재.

#
#
## Linux based keylogger
###Why Linux??
1. 안정적인 네트워크를 지원하면서도 무료인 리눅스를 서버로 사용되는 경우가 많음.
2. 오픈소스이기 때문에 커널 소스 또한 공개.
![http://cfile1.uf.tistory.com/image/1756624D4E4BE61E099380](http://cfile1.uf.tistory.com/image/1756624D4E4BE61E099380)

[그림 출처3] : [http://cfile1.uf.tistory.com/image/1756624D4E4BE61E099380](http://cfile1.uf.tistory.com/image/1756624D4E4BE61E099380) 

#
#
## How To Make A Keylogger(Software)
1. Windows : 윈도우 후킹에 사용되는 Win API SetWindowsHookEx(), GetAsyncKeyState()를 사용하는 방법 등등..

2. 👍 Linux : UserLevel Keylogger, **KernelLevel Keylogger**

3. GPU-based 



![http://cfile22.uf.tistory.com/image/2166D34A58390513121F10](http://cfile22.uf.tistory.com/image/2166D34A58390513121F10)

[그림 출처 4] : [http://cfile22.uf.tistory.com/image/2166D34A58390513121F10](http://cfile22.uf.tistory.com/image/2166D34A58390513121F10)
#
#
## UserLevel Keylogger
> ● 작성하기 편리함

> ● 기초적인 후킹 기술 사용  =>  탐지되기 쉬움

> ex) API를 통해 keystrockes를 모니터링하는 방식. GetAsyncKeyState()를 사용

## KernelLevel Keylogger

> **● 커널 내부로 삽입하는 방식을 통해 키로거를 구현  =>  UserLevel Keylogger에 비해 탐지가 어려운 특징**

> **● 특정 System call(sys_read, sys_write), Driver 후킹하는 방식을 통해 구현 
=> 커널 무결성과 코드 검사 툴에 의해 감지될 수 있는 단점**

> **● sys_read, sys_write 시스템 콜 사용으로 전체 시스템이 불안정해지고 느려지는 단점**

> **● tty 버퍼 프로세싱 함수를 가로채는 방법도 존재.**

> **● Interrupt handler 이용하는 방식 => 플랫폼 의존적인 특징으로 이식성이 낮음.**

> ● ****linux_keyboard_notifiers를 활용한 방식****









***


##[Back to Home](https://github.com/Oss9935/-OSS-keylogger/wiki)

##NEXT : [키로거 분석](https://github.com/Oss9935/-OSS-keylogger/wiki/%ED%82%A4%EB%A1%9C%EA%B1%B0-%EB%B6%84%EC%84%9D)
![http://cfile30.uf.tistory.com/image/225AAF4952D7E9033D5DA2](http://cfile30.uf.tistory.com/image/225AAF4952D7E9033D5DA2)
## Keylogger?
키보드를 통한 입력의 기록을 도청하는 장치.

**소프트웨어 방식**과 하드웨어 방식 모두 존재.


## Linux based keylogger
###Why Linux??
1. 안정적인 네트워크를 지원하면서도 무료인 리눅스를 서버로 사용되는 경우가 많음.
2. 오픈소스이기 때문에 커널 소스 또한 공개.
![http://cfile1.uf.tistory.com/image/1756624D4E4BE61E099380](http://cfile1.uf.tistory.com/image/1756624D4E4BE61E099380)


## How To Make A Keylogger
1. Windows : 윈도우 후킹에 사용되는 Win API SetWindowsHookEx(), GetAsyncKeyState()를 사용하는 방법 등등..
2. 👍 Linux : UserLevel Keylogger, **KernelLevel Keylogger**


## KernelLevel Keylogger
커널 내부로 삽입하는 방식을 통해 키로거를 구현하여 UserLevel Keylogger에 비해 탐지가 어려운 특징

1. System Call 이용 : 

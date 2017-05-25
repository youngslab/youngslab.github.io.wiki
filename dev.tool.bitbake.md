
## Bitbake 실행 순서
- fetch > unpack > configure > patch(없으면 생략) > complile > .......
		 
## Commands 
- `-fc configure`  : 여기까지만 실행
- `-fC compile`    : 여기서부터 실행하여 끝까지
- `-c cleansstate` : 소스 clean
- `-c devshell`    : devshell을 이용하여 소스 build debugging
- `-v`             : log 확인


## References
- [User Manual](http://www.yoctoproject.org/docs/current/bitbake-user-manual/bitbake-user-manual.html)

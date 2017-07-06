

# gdb commands.

- [gdb reference card](https://web.stanford.edu/class/cs107/gdb_refcard.pdf)
- etc..
- compile 단계에서 '-g' option으로 symbol이 binary에 포함되도록 한다. (windows 와 다르게 symbol file이 따로 생성 되지 않는다)

## remote debugging

* serside
  - gdbserver --attach :9999 test_program

* client side
  - cgdb -d/xxxx/gdb ( 해당 target으로 compile되 gdb) 
  - gdb) symbol-file test_program
  - gdb) target remote xxx.xxx.xxx.xxx:9999 

 
```
This GDB was configured as "x86_64-linux-gnu".
This GDB was configured as "--host=i686-oesdk-linux --target=aarch64-gnu-linux".
```






## cgdb

* command mode ('esc' key)
  * F7 : Step out
  * F8 : Step
  * F10 : Step in
  * o : 소스코드 리스트
  * t : one-shot break
  * space : break on/off
  * +/- : 창 크기 조절
  * / : 검색

* gdb mode ('i' key)




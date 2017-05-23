
아래와 같이 one way hash function을 사용하여 digest를 생성하여 저장하는 방식을 택한다. 
password -> one-way hash function -> digest

hash function은 기본적으로 짧은 시간안에 데이터를 검색하기 위해 만들어진 방법이나 암호학에서 널리 쓰이며, 한계를 갖고 있다. 
  - 인식 가능성 (recognizability) : rainbow table
  - 속도 (speed) : hash func의 속도는 매우 빨라 많은 digest를 생성 비교 할 수 있다. 

위의 단점을 보완하기 위해 아래의 기법이 추가됨. 
  - salting : 원래의 문자열 + 임의의 문자열(salt) -> hashing -> digest. 
  - key stretching : recursive 하게 hashing 하도록 하게 하여 시간을 오래 소요하게 한다. 

- adaptive key derivation function 
  - PBKDF2
  - bcrypt
  - scrypt


## References
- [안전한 패스워드 저장 - Naver D2](http://d2.naver.com/helloworld/318732)
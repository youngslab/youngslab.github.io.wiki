




# database types

- new sql 
  - ['구글 스패너'···막 오르는 SQL 데이터베이스 새 시대](http://www.ciokorea.com/news/34274#csidx5d16ebb0db215bd8e95097b098a2597)


# sqlite3 
  - reuse db. 
  - bind to statement 

    ```cpp
    sqlite3_bind_text(stmt, 1, name, -1, SQLITE_STATIC); 
    ```

# Techniques


## range query 

* `Select * from Animals LIMIT 100 OFFSET 50 `
* negative limit : unlimited
* negative offset : from 0
* references 
  * [link](https://stackoverflow.com/questions/3325515/sqlite-limit-offset-query)
  * [](http://sqlite.org/lang_select.html)


# References.
  - [DB 공부방법 찾기 by 이병국](http://handam.tistory.com/171)

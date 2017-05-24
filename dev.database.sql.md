



# sqlite3 
  - reuse db. 
  - bind to statement 

    ```cpp
    sqlite3_bind_text(stmt, 1, name, -1, SQLITE_STATIC); 
    ```

# Techniques

  - range query : [link](https://stackoverflow.com/questions/3325515/sqlite-limit-offset-query)
  `Select * from Animals LIMIT 100 OFFSET 50`

 
   




# References.
  - [DB 공부방법 찾기 by 이병국](http://handam.tistory.com/171)

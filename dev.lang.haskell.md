

* algebraic data type.

  - keywords : type, type variable, record(feild name)

```haskell
data Tree a = Leaf { element :: a }
            | Fort { element :: a , 
                     left    :: Tree a , 
                     right   :: Tree a }
```


## REPL
- `:{ .. :}` : 여러 행 입력

## Tutorials
- http://learnyouahaskell.com/chapters
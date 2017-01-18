### startup / shutdown extension similar to this (from slate extension)

***
```haskell
    ghcLexer :: Action ()
    ghcLexer= do
        onInit startLexer
        onEvent lex
        onExit shutdownLexer
```

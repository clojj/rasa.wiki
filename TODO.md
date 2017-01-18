### startup / shutdown extension similar to this (from slate extension)

***
```haskell
    ghcLexer :: Action ()
    ghcLexer= do
        onInit startLexer
        on... lex
        onExit shutdownLexer
```

### seq the lense-setter in Directivs.hs ?
#20

### startup / shutdown extension similar to this (from slate extension)

***
```haskell
    ghcLexer :: Action ()
    ghcLexer= do
        onInit startLexer
        onEvent lexIt
        onExit shutdownLexer
```

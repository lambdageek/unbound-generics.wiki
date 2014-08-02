Welcome to the [unbound-generics](http://git.io/8yw3uQ) wiki!

# Overview

So the basic plan is to follow the design of [the original unbound library](http://hackage.haskell.org/package/unbound) but to use `Data.Typeable` and `GHC.Generics` instead of [RepLib](http://hackage.haskell.org/package/RepLib) for the datatype-generic portions.

The goal, I think, eventually is to let you replace:

```haskell
    import Generics.RepLib
    import Unbound.LocallyNameless    

    data MyType =  ...

    $(derive [''MyType])

    instance Alpha MyType
```

by

```haskell
    {-# LANGUAGE DeriveGeneric #-}
    import GHC.Generics

    import Unbound.Generics.LocallyNameless

    data MyType = ...
         deriving Generic

    instance Alpha MyType
```

and have everything continue working.

## Why bother?

One less library depenedency (on the theory that `GHC.Generics` comes for free with `base >= 4.6`).
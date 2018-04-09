# Task abstraction

We define task as a independent function with internal state:

```
f ( IN ) -> OUT
```

which - while running - support communication in two directions:
* inbound `Query` which can modify its state and behaviour (eg. terminate, change call params or invoke `StateUpdate` callback)
* outbound `StateUpdate` callback, which sends current state to entity given at task creation or via `Query`

This embraces inter-task as well as world-task communication.

![golem task](https://user-images.githubusercontent.com/12720209/38430745-66defc78-39c2-11e8-97d9-27a66b3b49f9.png)

# A 'Big picture'

Will be subject to criticism and change

![Task](https://user-images.githubusercontent.com/12720209/38430668-3196bdee-39c2-11e8-8c86-18bc89c85082.jpg)

# muzak examples

Worked examples for muzak: each one shows a small input with a keepalive watch problem and the exact report it produces.

## Example 1

```
$ muzak sample1.txt
muzak: request 1: warn (keepalive watch)
```

Exit status: 1.

## Example 2

```
$ muzak sample2.txt
muzak: request 2: fix (keepalive watch)
```

Exit status: 1.

## Example 3

```
$ muzak sample3.txt
muzak: request 3: ok (keepalive watch)
```

Exit status: 0.


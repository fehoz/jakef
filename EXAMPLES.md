# qobef examples

Worked examples for qobef: each one shows a small input with a missed scan problem and the exact report it produces.

## Example 1

```
$ qobef sample1.txt
qobef: expression 1: ok (missed scan)
```

Exit status: 0.

## Example 2

```
$ qobef sample2.txt
qobef: expression 2: fix (missed scan)
```

Exit status: 1.

## Example 3

```
$ qobef sample3.txt
qobef: expression 3: warn (missed scan)
```

Exit status: 1.


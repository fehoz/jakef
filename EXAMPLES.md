# qemef examples

Worked examples for qemef: each one shows a small input with a secret fix problem and the exact report it produces.

## Example 1

```
$ qemef sample1.txt
qemef: variable 1: warn (secret fix)
```

Exit status: 1.

## Example 2

```
$ qemef sample2.txt
qemef: variable 2: ok (secret fix)
```

Exit status: 0.

## Example 3

```
$ qemef sample3.txt
qemef: variable 3: fix (secret fix)
```

Exit status: 1.


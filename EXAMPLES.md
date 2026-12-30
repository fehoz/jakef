# gitec examples

Worked examples for gitec: each one shows a small input with a vary guard problem and the exact report it produces.

## Example 1

```
$ gitec sample1.txt
gitec: request 1: ok (vary guard)
```

Exit status: 0.

## Example 2

```
$ gitec sample2.txt
gitec: request 2: warn (vary guard)
```

Exit status: 1.

## Example 3

```
$ gitec sample3.txt
gitec: request 3: warn (vary guard)
```

Exit status: 1.


# mehuf examples

Worked examples for mehuf: each one shows a small input with a csp lint problem and the exact report it produces.

## Example 1

```
$ mehuf sample1.txt
mehuf: request 1: warn (csp lint)
```

Exit status: 1.

## Example 2

```
$ mehuf sample2.txt
mehuf: request 2: fix (csp lint)
```

Exit status: 1.

## Example 3

```
$ mehuf sample3.txt
mehuf: request 3: ok (csp lint)
```

Exit status: 0.


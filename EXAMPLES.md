# jarur examples

Worked examples for jarur: each one shows a small input with a hsts guard problem and the exact report it produces.

## Example 1

```
$ jarur sample1.txt
jarur: request 1: ok (hsts guard)
```

Exit status: 0.

## Example 2

```
$ jarur sample2.txt
jarur: request 2: fix (hsts guard)
```

Exit status: 1.

## Example 3

```
$ jarur sample3.txt
jarur: request 3: warn (hsts guard)
```

Exit status: 1.


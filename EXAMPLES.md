# fuqev examples

Worked examples for fuqev: each one shows a small input with a cookie lint problem and the exact report it produces.

## Example 1

```
$ fuqev sample1.txt
fuqev: request 1: ok (cookie lint)
```

Exit status: 0.

## Example 2

```
$ fuqev sample2.txt
fuqev: request 2: fix (cookie lint)
```

Exit status: 1.

## Example 3

```
$ fuqev sample3.txt
fuqev: request 3: warn (cookie lint)
```

Exit status: 1.


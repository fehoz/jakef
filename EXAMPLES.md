# jemif examples

Worked examples for jemif: each one shows a small input with a mime guard problem and the exact report it produces.

## Example 1

```
$ jemif sample1.txt
jemif: request 1: ok (mime guard)
```

Exit status: 0.

## Example 2

```
$ jemif sample2.txt
jemif: request 2: ok (mime guard)
```

Exit status: 0.

## Example 3

```
$ jemif sample3.txt
jemif: request 3: fix (mime guard)
```

Exit status: 1.


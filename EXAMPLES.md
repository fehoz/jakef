# goxar examples

Worked examples for goxar: each one shows a small input with a retry guard problem and the exact report it produces.

## Example 1

```
$ goxar sample1.txt
goxar: request 1: ok (retry guard)
```

Exit status: 0.

## Example 2

```
$ goxar sample2.txt
goxar: request 2: fix (retry guard)
```

Exit status: 1.

## Example 3

```
$ goxar sample3.txt
goxar: request 3: ok (retry guard)
```

Exit status: 0.


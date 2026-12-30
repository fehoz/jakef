# fatus examples

Worked examples for fatus: each one shows a small input with a footnote lint problem and the exact report it produces.

## Example 1

```
$ fatus sample1.txt
fatus: file 1: fix (footnote lint)
```

Exit status: 1.

## Example 2

```
$ fatus sample2.txt
fatus: file 2: fix (footnote lint)
```

Exit status: 1.

## Example 3

```
$ fatus sample3.txt
fatus: file 3: ok (footnote lint)
```

Exit status: 0.


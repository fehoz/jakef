# qelos examples

Worked examples for qelos: each one shows a small input with a null scan problem and the exact report it produces.

## Example 1

```
$ qelos sample1.txt
qelos: row 1: warn (null scan)
```

Exit status: 1.

## Example 2

```
$ qelos sample2.txt
qelos: row 2: fix (null scan)
```

Exit status: 1.

## Example 3

```
$ qelos sample3.txt
qelos: row 3: ok (null scan)
```

Exit status: 0.


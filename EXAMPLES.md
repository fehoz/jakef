# suwix examples

Worked examples for suwix: each one shows a small input with a bom lint problem and the exact report it produces.

## Example 1

```
$ suwix sample1.txt
suwix: row 1: fix (bom lint)
```

Exit status: 1.

## Example 2

```
$ suwix sample2.txt
suwix: row 2: fix (bom lint)
```

Exit status: 1.

## Example 3

```
$ suwix sample3.txt
suwix: row 3: warn (bom lint)
```

Exit status: 1.


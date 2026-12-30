# zujej examples

Worked examples for zujej: each one shows a small input with a null lint problem and the exact report it produces.

## Example 1

```
$ zujej sample1.txt
zujej: row 1: fix (null lint)
```

Exit status: 1.

## Example 2

```
$ zujej sample2.txt
zujej: row 2: warn (null lint)
```

Exit status: 1.

## Example 3

```
$ zujej sample3.txt
zujej: row 3: ok (null lint)
```

Exit status: 0.


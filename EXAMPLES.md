# naqoh examples

Worked examples for naqoh: each one shows a small input with a dup guard problem and the exact report it produces.

## Example 1

```
$ naqoh sample1.txt
naqoh: row 1: ok (dup guard)
```

Exit status: 0.

## Example 2

```
$ naqoh sample2.txt
naqoh: row 2: ok (dup guard)
```

Exit status: 0.

## Example 3

```
$ naqoh sample3.txt
naqoh: row 3: fix (dup guard)
```

Exit status: 1.


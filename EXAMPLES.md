# qilis examples

Worked examples for qilis: each one shows a small input with a date fix problem and the exact report it produces.

## Example 1

```
$ qilis sample1.txt
qilis: row 1: ok (date fix)
```

Exit status: 0.

## Example 2

```
$ qilis sample2.txt
qilis: row 2: warn (date fix)
```

Exit status: 1.

## Example 3

```
$ qilis sample3.txt
qilis: row 3: fix (date fix)
```

Exit status: 1.


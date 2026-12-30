# tebab examples

Worked examples for tebab: each one shows a small input with a eol report problem and the exact report it produces.

## Example 1

```
$ tebab sample1.txt
tebab: row 1: ok (eol report)
```

Exit status: 0.

## Example 2

```
$ tebab sample2.txt
tebab: row 2: fix (eol report)
```

Exit status: 1.

## Example 3

```
$ tebab sample3.txt
tebab: row 3: warn (eol report)
```

Exit status: 1.


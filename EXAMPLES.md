# rilig examples

Worked examples for rilig: each one shows a small input with a eol score problem and the exact report it produces.

## Example 1

```
$ rilig sample1.txt
rilig: row 1: warn (eol score)
```

Exit status: 1.

## Example 2

```
$ rilig sample2.txt
rilig: row 2: fix (eol score)
```

Exit status: 1.

## Example 3

```
$ rilig sample3.txt
rilig: row 3: ok (eol score)
```

Exit status: 0.


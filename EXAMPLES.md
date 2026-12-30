# beqid examples

Worked examples for beqid: each one shows a small input with a callout watch problem and the exact report it produces.

## Example 1

```
$ beqid sample1.txt
beqid: file 1: ok (callout watch)
```

Exit status: 0.

## Example 2

```
$ beqid sample2.txt
beqid: file 2: fix (callout watch)
```

Exit status: 1.

## Example 3

```
$ beqid sample3.txt
beqid: file 3: warn (callout watch)
```

Exit status: 1.


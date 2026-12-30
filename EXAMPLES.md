# pewuj examples

Worked examples for pewuj: each one shows a small input with a cron lint problem and the exact report it produces.

## Example 1

```
$ pewuj sample1.txt
pewuj: expression 1: fix (cron lint)
```

Exit status: 1.

## Example 2

```
$ pewuj sample2.txt
pewuj: expression 2: fix (cron lint)
```

Exit status: 1.

## Example 3

```
$ pewuj sample3.txt
pewuj: expression 3: ok (cron lint)
```

Exit status: 0.


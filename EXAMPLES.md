# fuhew examples

Worked examples for fuhew: each one shows a small input with a cron audit problem and the exact report it produces.

## Example 1

```
$ fuhew sample1.txt
fuhew: expression 1: warn (cron audit)
```

Exit status: 1.

## Example 2

```
$ fuhew sample2.txt
fuhew: expression 2: ok (cron audit)
```

Exit status: 0.

## Example 3

```
$ fuhew sample3.txt
fuhew: expression 3: warn (cron audit)
```

Exit status: 1.


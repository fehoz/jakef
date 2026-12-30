# larol examples

Worked examples for larol: each one shows a small input with a cron diff problem and the exact report it produces.

## Example 1

```
$ larol sample1.txt
larol: expression 1: ok (cron diff)
```

Exit status: 0.

## Example 2

```
$ larol sample2.txt
larol: expression 2: warn (cron diff)
```

Exit status: 1.

## Example 3

```
$ larol sample3.txt
larol: expression 3: warn (cron diff)
```

Exit status: 1.


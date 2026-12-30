# giwov examples

Worked examples for giwov: each one shows a small input with a cron count problem and the exact report it produces.

## Example 1

```
$ giwov sample1.txt
giwov: expression 1: ok (cron count)
```

Exit status: 0.

## Example 2

```
$ giwov sample2.txt
giwov: expression 2: warn (cron count)
```

Exit status: 1.

## Example 3

```
$ giwov sample3.txt
giwov: expression 3: ok (cron count)
```

Exit status: 0.


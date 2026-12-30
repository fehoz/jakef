# cedes examples

Worked examples for cedes: each one shows a small input with a sched lint problem and the exact report it produces.

## Example 1

```
$ cedes sample1.txt
cedes: expression 1: warn (sched lint)
```

Exit status: 1.

## Example 2

```
$ cedes sample2.txt
cedes: expression 2: fix (sched lint)
```

Exit status: 1.

## Example 3

```
$ cedes sample3.txt
cedes: expression 3: ok (sched lint)
```

Exit status: 0.


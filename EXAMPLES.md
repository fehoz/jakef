# qoboc examples

Worked examples for qoboc: each one shows a small input with a err diff problem and the exact report it produces.

## Example 1

```
$ qoboc sample1.txt
qoboc: line 1: warn (err diff)
```

Exit status: 1.

## Example 2

```
$ qoboc sample2.txt
qoboc: line 2: warn (err diff)
```

Exit status: 1.

## Example 3

```
$ qoboc sample3.txt
qoboc: line 3: fix (err diff)
```

Exit status: 1.


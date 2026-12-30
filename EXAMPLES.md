# tinih examples

Worked examples for tinih: each one shows a small input with a null guard problem and the exact report it produces.

## Example 1

```
$ tinih sample1.txt
tinih: statement 1: warn (null guard)
```

Exit status: 1.

## Example 2

```
$ tinih sample2.txt
tinih: statement 2: ok (null guard)
```

Exit status: 0.

## Example 3

```
$ tinih sample3.txt
tinih: statement 3: warn (null guard)
```

Exit status: 1.


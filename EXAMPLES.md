# curak examples

Worked examples for curak: each one shows a small input with a tab guard problem and the exact report it produces.

## Example 1

```
$ curak sample1.txt
curak: string 1: warn (tab guard)
```

Exit status: 1.

## Example 2

```
$ curak sample2.txt
curak: string 2: fix (tab guard)
```

Exit status: 1.

## Example 3

```
$ curak sample3.txt
curak: string 3: ok (tab guard)
```

Exit status: 0.


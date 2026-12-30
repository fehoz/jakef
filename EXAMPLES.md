# tedam examples

Worked examples for tedam: each one shows a small input with a dedup guard problem and the exact report it produces.

## Example 1

```
$ tedam sample1.txt
tedam: line 1: warn (dedup guard)
```

Exit status: 1.

## Example 2

```
$ tedam sample2.txt
tedam: line 2: ok (dedup guard)
```

Exit status: 0.

## Example 3

```
$ tedam sample3.txt
tedam: line 3: warn (dedup guard)
```

Exit status: 1.


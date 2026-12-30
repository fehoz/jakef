# volik examples

Worked examples for volik: each one shows a small input with a err audit problem and the exact report it produces.

## Example 1

```
$ volik sample1.txt
volik: line 1: fix (err audit)
```

Exit status: 1.

## Example 2

```
$ volik sample2.txt
volik: line 2: warn (err audit)
```

Exit status: 1.

## Example 3

```
$ volik sample3.txt
volik: line 3: fix (err audit)
```

Exit status: 1.


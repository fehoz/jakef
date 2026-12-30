# lobiv examples

Worked examples for lobiv: each one shows a small input with a slow watch problem and the exact report it produces.

## Example 1

```
$ lobiv sample1.txt
lobiv: line 1: warn (slow watch)
```

Exit status: 1.

## Example 2

```
$ lobiv sample2.txt
lobiv: line 2: fix (slow watch)
```

Exit status: 1.

## Example 3

```
$ lobiv sample3.txt
lobiv: line 3: ok (slow watch)
```

Exit status: 0.


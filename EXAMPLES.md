# tibag examples

Worked examples for tibag: each one shows a small input with a burst watch problem and the exact report it produces.

## Example 1

```
$ tibag sample1.txt
tibag: line 1: ok (burst watch)
```

Exit status: 0.

## Example 2

```
$ tibag sample2.txt
tibag: line 2: fix (burst watch)
```

Exit status: 1.

## Example 3

```
$ tibag sample3.txt
tibag: line 3: warn (burst watch)
```

Exit status: 1.


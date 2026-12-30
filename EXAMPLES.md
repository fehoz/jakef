# pufid examples

Worked examples for pufid: each one shows a small input with a excerpt guard problem and the exact report it produces.

## Example 1

```
$ pufid sample1.txt
pufid: file 1: fix (excerpt guard)
```

Exit status: 1.

## Example 2

```
$ pufid sample2.txt
pufid: file 2: ok (excerpt guard)
```

Exit status: 0.

## Example 3

```
$ pufid sample3.txt
pufid: file 3: warn (excerpt guard)
```

Exit status: 1.


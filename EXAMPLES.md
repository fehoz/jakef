# pekoz examples

Worked examples for pekoz: each one shows a small input with a missed score problem and the exact report it produces.

## Example 1

```
$ pekoz sample1.txt
pekoz: expression 1: ok (missed score)
```

Exit status: 0.

## Example 2

```
$ pekoz sample2.txt
pekoz: expression 2: fix (missed score)
```

Exit status: 1.

## Example 3

```
$ pekoz sample3.txt
pekoz: expression 3: warn (missed score)
```

Exit status: 1.


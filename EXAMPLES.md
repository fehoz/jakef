# cirul examples

Worked examples for cirul: each one shows a small input with a pid report problem and the exact report it produces.

## Example 1

```
$ cirul sample1.txt
cirul: line 1: warn (pid report)
```

Exit status: 1.

## Example 2

```
$ cirul sample2.txt
cirul: line 2: ok (pid report)
```

Exit status: 0.

## Example 3

```
$ cirul sample3.txt
cirul: line 3: fix (pid report)
```

Exit status: 1.


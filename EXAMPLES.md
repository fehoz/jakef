# cokij examples

Worked examples for cokij: each one shows a small input with a field lint problem and the exact report it produces.

## Example 1

```
$ cokij sample1.txt
cokij: line 1: warn (field lint)
```

Exit status: 1.

## Example 2

```
$ cokij sample2.txt
cokij: line 2: ok (field lint)
```

Exit status: 0.

## Example 3

```
$ cokij sample3.txt
cokij: line 3: warn (field lint)
```

Exit status: 1.


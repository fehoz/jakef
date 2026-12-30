# xigir examples

Worked examples for xigir: each one shows a small input with a task lint problem and the exact report it produces.

## Example 1

```
$ xigir sample1.txt
xigir: file 1: warn (task lint)
```

Exit status: 1.

## Example 2

```
$ xigir sample2.txt
xigir: file 2: ok (task lint)
```

Exit status: 0.

## Example 3

```
$ xigir sample3.txt
xigir: file 3: fix (task lint)
```

Exit status: 1.


# kibez examples

Worked examples for kibez: each one shows a small input with a bigint lint problem and the exact report it produces.

## Example 1

```
$ kibez sample1.txt
kibez: document 1: ok (bigint lint)
```

Exit status: 0.

## Example 2

```
$ kibez sample2.txt
kibez: document 2: fix (bigint lint)
```

Exit status: 1.

## Example 3

```
$ kibez sample3.txt
kibez: document 3: fix (bigint lint)
```

Exit status: 1.


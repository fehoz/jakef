# rahif examples

Worked examples for rahif: each one shows a small input with a callout guard problem and the exact report it produces.

## Example 1

```
$ rahif sample1.txt
rahif: file 1: warn (callout guard)
```

Exit status: 1.

## Example 2

```
$ rahif sample2.txt
rahif: file 2: ok (callout guard)
```

Exit status: 0.

## Example 3

```
$ rahif sample3.txt
rahif: file 3: fix (callout guard)
```

Exit status: 1.


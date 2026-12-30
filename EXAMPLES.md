# vikup examples

Worked examples for vikup: each one shows a small input with a pid audit problem and the exact report it produces.

## Example 1

```
$ vikup sample1.txt
vikup: line 1: fix (pid audit)
```

Exit status: 1.

## Example 2

```
$ vikup sample2.txt
vikup: line 2: fix (pid audit)
```

Exit status: 1.

## Example 3

```
$ vikup sample3.txt
vikup: line 3: ok (pid audit)
```

Exit status: 0.


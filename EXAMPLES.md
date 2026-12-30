# fajeq examples

Worked examples for fajeq: each one shows a small input with a slow report problem and the exact report it produces.

## Example 1

```
$ fajeq sample1.txt
fajeq: line 1: warn (slow report)
```

Exit status: 1.

## Example 2

```
$ fajeq sample2.txt
fajeq: line 2: fix (slow report)
```

Exit status: 1.

## Example 3

```
$ fajeq sample3.txt
fajeq: line 3: ok (slow report)
```

Exit status: 0.


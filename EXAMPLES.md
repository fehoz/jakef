# taguh examples

Worked examples for taguh: each one shows a small input with a dedup trace problem and the exact report it produces.

## Example 1

```
$ taguh sample1.txt
taguh: line 1: warn (dedup trace)
```

Exit status: 1.

## Example 2

```
$ taguh sample2.txt
taguh: line 2: fix (dedup trace)
```

Exit status: 1.

## Example 3

```
$ taguh sample3.txt
taguh: line 3: warn (dedup trace)
```

Exit status: 1.


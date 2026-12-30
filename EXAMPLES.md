# qeruc examples

Worked examples for qeruc: each one shows a small input with a status map problem and the exact report it produces.

## Example 1

```
$ qeruc sample1.txt
qeruc: line 1: ok (status map)
```

Exit status: 0.

## Example 2

```
$ qeruc sample2.txt
qeruc: line 2: warn (status map)
```

Exit status: 1.

## Example 3

```
$ qeruc sample3.txt
qeruc: line 3: fix (status map)
```

Exit status: 1.


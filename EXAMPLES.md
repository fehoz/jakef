# qubed examples

Worked examples for qubed: each one shows a small input with a slow lint problem and the exact report it produces.

## Example 1

```
$ qubed sample1.txt
qubed: line 1: ok (slow lint)
```

Exit status: 0.

## Example 2

```
$ qubed sample2.txt
qubed: line 2: fix (slow lint)
```

Exit status: 1.

## Example 3

```
$ qubed sample3.txt
qubed: line 3: warn (slow lint)
```

Exit status: 1.


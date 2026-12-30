# norok examples

Worked examples for norok: each one shows a small input with a field guard problem and the exact report it produces.

## Example 1

```
$ norok sample1.txt
norok: line 1: warn (field guard)
```

Exit status: 1.

## Example 2

```
$ norok sample2.txt
norok: line 2: warn (field guard)
```

Exit status: 1.

## Example 3

```
$ norok sample3.txt
norok: line 3: fix (field guard)
```

Exit status: 1.


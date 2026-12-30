# lorep examples

Worked examples for lorep: each one shows a small input with a trace lint problem and the exact report it produces.

## Example 1

```
$ lorep sample1.txt
lorep: line 1: warn (trace lint)
```

Exit status: 1.

## Example 2

```
$ lorep sample2.txt
lorep: line 2: warn (trace lint)
```

Exit status: 1.

## Example 3

```
$ lorep sample3.txt
lorep: line 3: fix (trace lint)
```

Exit status: 1.


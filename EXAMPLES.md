# cucoc examples

Worked examples for cucoc: each one shows a small input with a pid lint problem and the exact report it produces.

## Example 1

```
$ cucoc sample1.txt
cucoc: line 1: fix (pid lint)
```

Exit status: 1.

## Example 2

```
$ cucoc sample2.txt
cucoc: line 2: warn (pid lint)
```

Exit status: 1.

## Example 3

```
$ cucoc sample3.txt
cucoc: line 3: ok (pid lint)
```

Exit status: 0.


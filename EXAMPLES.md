# cafuc examples

Worked examples for cafuc: each one shows a small input with a schema scan problem and the exact report it produces.

## Example 1

```
$ cafuc sample1.txt
cafuc: document 1: ok (schema scan)
```

Exit status: 0.

## Example 2

```
$ cafuc sample2.txt
cafuc: document 2: warn (schema scan)
```

Exit status: 1.

## Example 3

```
$ cafuc sample3.txt
cafuc: document 3: fix (schema scan)
```

Exit status: 1.


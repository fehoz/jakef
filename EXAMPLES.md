# cikim examples

Worked examples for cikim: each one shows a small input with a err watch problem and the exact report it produces.

## Example 1

```
$ cikim sample1.txt
cikim: line 1: ok (err watch)
```

Exit status: 0.

## Example 2

```
$ cikim sample2.txt
cikim: line 2: warn (err watch)
```

Exit status: 1.

## Example 3

```
$ cikim sample3.txt
cikim: line 3: warn (err watch)
```

Exit status: 1.


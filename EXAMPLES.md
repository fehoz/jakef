# neduc examples

Worked examples for neduc: each one shows a small input with a journal lint problem and the exact report it produces.

## Example 1

```
$ neduc sample1.txt
neduc: statement 1: warn (journal lint)
```

Exit status: 1.

## Example 2

```
$ neduc sample2.txt
neduc: statement 2: fix (journal lint)
```

Exit status: 1.

## Example 3

```
$ neduc sample3.txt
neduc: statement 3: ok (journal lint)
```

Exit status: 0.


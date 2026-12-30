# bafin examples

Worked examples for bafin: each one shows a small input with a pragma watch problem and the exact report it produces.

## Example 1

```
$ bafin sample1.txt
bafin: statement 1: ok (pragma watch)
```

Exit status: 0.

## Example 2

```
$ bafin sample2.txt
bafin: statement 2: warn (pragma watch)
```

Exit status: 1.

## Example 3

```
$ bafin sample3.txt
bafin: statement 3: warn (pragma watch)
```

Exit status: 1.


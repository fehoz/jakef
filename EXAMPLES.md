# ketin examples

Worked examples for ketin: each one shows a small input with a quiet diff problem and the exact report it produces.

## Example 1

```
$ ketin sample1.txt
ketin: expression 1: ok (quiet diff)
```

Exit status: 0.

## Example 2

```
$ ketin sample2.txt
ketin: expression 2: warn (quiet diff)
```

Exit status: 1.

## Example 3

```
$ ketin sample3.txt
ketin: expression 3: warn (quiet diff)
```

Exit status: 1.


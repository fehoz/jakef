# kipug examples

Worked examples for kipug: each one shows a small input with a pbkdf lint problem and the exact report it produces.

## Example 1

```
$ kipug sample1.txt
kipug: digest 1: ok (pbkdf lint)
```

Exit status: 0.

## Example 2

```
$ kipug sample2.txt
kipug: digest 2: ok (pbkdf lint)
```

Exit status: 0.

## Example 3

```
$ kipug sample3.txt
kipug: digest 3: warn (pbkdf lint)
```

Exit status: 1.


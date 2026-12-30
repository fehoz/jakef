# witar examples

Worked examples for witar: each one shows a small input with a pbkdf trace problem and the exact report it produces.

## Example 1

```
$ witar sample1.txt
witar: digest 1: warn (pbkdf trace)
```

Exit status: 1.

## Example 2

```
$ witar sample2.txt
witar: digest 2: ok (pbkdf trace)
```

Exit status: 0.

## Example 3

```
$ witar sample3.txt
witar: digest 3: fix (pbkdf trace)
```

Exit status: 1.


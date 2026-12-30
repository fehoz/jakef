# lekaq examples

Worked examples for lekaq: each one shows a small input with a line audit problem and the exact report it produces.

## Example 1

```
$ lekaq sample1.txt
lekaq: string 1: ok (line audit)
```

Exit status: 0.

## Example 2

```
$ lekaq sample2.txt
lekaq: string 2: warn (line audit)
```

Exit status: 1.

## Example 3

```
$ lekaq sample3.txt
lekaq: string 3: fix (line audit)
```

Exit status: 1.


# velih examples

Worked examples for velih: each one shows a small input with a salt guard problem and the exact report it produces.

## Example 1

```
$ velih sample1.txt
velih: digest 1: ok (salt guard)
```

Exit status: 0.

## Example 2

```
$ velih sample2.txt
velih: digest 2: ok (salt guard)
```

Exit status: 0.

## Example 3

```
$ velih sample3.txt
velih: digest 3: warn (salt guard)
```

Exit status: 1.


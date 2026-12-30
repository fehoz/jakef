# gutem examples

Worked examples for gutem: each one shows a small input with a hmac count problem and the exact report it produces.

## Example 1

```
$ gutem sample1.txt
gutem: digest 1: ok (hmac count)
```

Exit status: 0.

## Example 2

```
$ gutem sample2.txt
gutem: digest 2: fix (hmac count)
```

Exit status: 1.

## Example 3

```
$ gutem sample3.txt
gutem: digest 3: fix (hmac count)
```

Exit status: 1.


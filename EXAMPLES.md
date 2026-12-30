# bacob examples

Worked examples for bacob: each one shows a small input with a hmac lint problem and the exact report it produces.

## Example 1

```
$ bacob sample1.txt
bacob: digest 1: ok (hmac lint)
```

Exit status: 0.

## Example 2

```
$ bacob sample2.txt
bacob: digest 2: warn (hmac lint)
```

Exit status: 1.

## Example 3

```
$ bacob sample3.txt
bacob: digest 3: warn (hmac lint)
```

Exit status: 1.


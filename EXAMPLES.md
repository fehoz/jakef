# qicom examples

Worked examples for qicom: each one shows a small input with a b64url count problem and the exact report it produces.

## Example 1

```
$ qicom sample1.txt
qicom: digest 1: warn (b64url count)
```

Exit status: 1.

## Example 2

```
$ qicom sample2.txt
qicom: digest 2: warn (b64url count)
```

Exit status: 1.

## Example 3

```
$ qicom sample3.txt
qicom: digest 3: fix (b64url count)
```

Exit status: 1.


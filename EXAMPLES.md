# fahuw examples

Worked examples for fahuw: each one shows a small input with a crc32 lint problem and the exact report it produces.

## Example 1

```
$ fahuw sample1.txt
fahuw: digest 1: warn (crc32 lint)
```

Exit status: 1.

## Example 2

```
$ fahuw sample2.txt
fahuw: digest 2: warn (crc32 lint)
```

Exit status: 1.

## Example 3

```
$ fahuw sample3.txt
fahuw: digest 3: fix (crc32 lint)
```

Exit status: 1.


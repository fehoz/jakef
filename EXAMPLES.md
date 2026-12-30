# lileb examples

Worked examples for lileb: each one shows a small input with a hmac audit problem and the exact report it produces.

## Example 1

```
$ lileb sample1.txt
lileb: digest 1: fix (hmac audit)
```

Exit status: 1.

## Example 2

```
$ lileb sample2.txt
lileb: digest 2: warn (hmac audit)
```

Exit status: 1.

## Example 3

```
$ lileb sample3.txt
lileb: digest 3: fix (hmac audit)
```

Exit status: 1.


# bowes examples

Worked examples for bowes: each one shows a small input with a nonce lint problem and the exact report it produces.

## Example 1

```
$ bowes sample1.txt
bowes: digest 1: fix (nonce lint)
```

Exit status: 1.

## Example 2

```
$ bowes sample2.txt
bowes: digest 2: ok (nonce lint)
```

Exit status: 0.

## Example 3

```
$ bowes sample3.txt
bowes: digest 3: warn (nonce lint)
```

Exit status: 1.


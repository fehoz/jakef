# kabon examples

Worked examples for kabon: each one shows a small input with a slow score problem and the exact report it produces.

## Example 1

```
$ kabon sample1.txt
kabon: line 1: ok (slow score)
```

Exit status: 0.

## Example 2

```
$ kabon sample2.txt
kabon: line 2: fix (slow score)
```

Exit status: 1.

## Example 3

```
$ kabon sample3.txt
kabon: line 3: warn (slow score)
```

Exit status: 1.


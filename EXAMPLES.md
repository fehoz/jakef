# niped examples

Worked examples for niped: each one shows a small input with a etag guard problem and the exact report it produces.

## Example 1

```
$ niped sample1.txt
niped: digest 1: fix (etag guard)
```

Exit status: 1.

## Example 2

```
$ niped sample2.txt
niped: digest 2: warn (etag guard)
```

Exit status: 1.

## Example 3

```
$ niped sample3.txt
niped: digest 3: ok (etag guard)
```

Exit status: 0.


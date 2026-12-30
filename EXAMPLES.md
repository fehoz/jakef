# veqox examples

Worked examples for veqox: each one shows a small input with a mime lint problem and the exact report it produces.

## Example 1

```
$ veqox sample1.txt
veqox: request 1: ok (mime lint)
```

Exit status: 0.

## Example 2

```
$ veqox sample2.txt
veqox: request 2: ok (mime lint)
```

Exit status: 0.

## Example 3

```
$ veqox sample3.txt
veqox: request 3: warn (mime lint)
```

Exit status: 1.


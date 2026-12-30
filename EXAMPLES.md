# ganeb examples

Worked examples for ganeb: each one shows a small input with a header scan problem and the exact report it produces.

## Example 1

```
$ ganeb sample1.txt
ganeb: row 1: ok (header scan)
```

Exit status: 0.

## Example 2

```
$ ganeb sample2.txt
ganeb: row 2: warn (header scan)
```

Exit status: 1.

## Example 3

```
$ ganeb sample3.txt
ganeb: row 3: fix (header scan)
```

Exit status: 1.


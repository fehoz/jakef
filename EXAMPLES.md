# givup examples

Worked examples for givup: each one shows a small input with a ragged scan problem and the exact report it produces.

## Example 1

```
$ givup sample1.txt
givup: row 1: ok (ragged scan)
```

Exit status: 0.

## Example 2

```
$ givup sample2.txt
givup: row 2: warn (ragged scan)
```

Exit status: 1.

## Example 3

```
$ givup sample3.txt
givup: row 3: fix (ragged scan)
```

Exit status: 1.


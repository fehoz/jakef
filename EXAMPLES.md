# deqab examples

Worked examples for deqab: each one shows a small input with a eol diff problem and the exact report it produces.

## Example 1

```
$ deqab sample1.txt
deqab: row 1: fix (eol diff)
```

Exit status: 1.

## Example 2

```
$ deqab sample2.txt
deqab: row 2: fix (eol diff)
```

Exit status: 1.

## Example 3

```
$ deqab sample3.txt
deqab: row 3: warn (eol diff)
```

Exit status: 1.


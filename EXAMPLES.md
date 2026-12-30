# mimeq examples

Worked examples for mimeq: each one shows a small input with a req audit problem and the exact report it produces.

## Example 1

```
$ mimeq sample1.txt
mimeq: variable 1: warn (req audit)
```

Exit status: 1.

## Example 2

```
$ mimeq sample2.txt
mimeq: variable 2: ok (req audit)
```

Exit status: 0.

## Example 3

```
$ mimeq sample3.txt
mimeq: variable 3: warn (req audit)
```

Exit status: 1.


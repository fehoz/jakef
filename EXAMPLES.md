# puwac examples

Worked examples for puwac: each one shows a small input with a dup lint problem and the exact report it produces.

## Example 1

```
$ puwac sample1.txt
puwac: row 1: ok (dup lint)
```

Exit status: 0.

## Example 2

```
$ puwac sample2.txt
puwac: row 2: warn (dup lint)
```

Exit status: 1.

## Example 3

```
$ puwac sample3.txt
puwac: row 3: fix (dup lint)
```

Exit status: 1.


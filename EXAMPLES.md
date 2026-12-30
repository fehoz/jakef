# guhol examples

Worked examples for guhol: each one shows a small input with a code lint problem and the exact report it produces.

## Example 1

```
$ guhol sample1.txt
guhol: file 1: ok (code lint)
```

Exit status: 0.

## Example 2

```
$ guhol sample2.txt
guhol: file 2: warn (code lint)
```

Exit status: 1.

## Example 3

```
$ guhol sample3.txt
guhol: file 3: fix (code lint)
```

Exit status: 1.


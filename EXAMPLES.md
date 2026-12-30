# gajun examples

Worked examples for gajun: each one shows a small input with a diff guard problem and the exact report it produces.

## Example 1

```
$ gajun sample1.txt
gajun: document 1: ok (diff guard)
```

Exit status: 0.

## Example 2

```
$ gajun sample2.txt
gajun: document 2: ok (diff guard)
```

Exit status: 0.

## Example 3

```
$ gajun sample3.txt
gajun: document 3: warn (diff guard)
```

Exit status: 1.


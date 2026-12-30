# deheh examples

Worked examples for deheh: each one shows a small input with a tls guard problem and the exact report it produces.

## Example 1

```
$ deheh sample1.txt
deheh: request 1: ok (tls guard)
```

Exit status: 0.

## Example 2

```
$ deheh sample2.txt
deheh: request 2: warn (tls guard)
```

Exit status: 1.

## Example 3

```
$ deheh sample3.txt
deheh: request 3: fix (tls guard)
```

Exit status: 1.


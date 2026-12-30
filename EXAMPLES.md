# vofiw examples

Worked examples for vofiw: each one shows a small input with a ndjson audit problem and the exact report it produces.

## Example 1

```
$ vofiw sample1.txt
vofiw: document 1: warn (ndjson audit)
```

Exit status: 1.

## Example 2

```
$ vofiw sample2.txt
vofiw: document 2: ok (ndjson audit)
```

Exit status: 0.

## Example 3

```
$ vofiw sample3.txt
vofiw: document 3: fix (ndjson audit)
```

Exit status: 1.


# xutax examples

Worked examples for xutax: each one shows a small input with a ndjson trace problem and the exact report it produces.

## Example 1

```
$ xutax sample1.txt
xutax: document 1: ok (ndjson trace)
```

Exit status: 0.

## Example 2

```
$ xutax sample2.txt
xutax: document 2: warn (ndjson trace)
```

Exit status: 1.

## Example 3

```
$ xutax sample3.txt
xutax: document 3: fix (ndjson trace)
```

Exit status: 1.


# kixob examples

Worked examples for kixob: each one shows a small input with a ndjson guard problem and the exact report it produces.

## Example 1

```
$ kixob sample1.txt
kixob: document 1: warn (ndjson guard)
```

Exit status: 1.

## Example 2

```
$ kixob sample2.txt
kixob: document 2: warn (ndjson guard)
```

Exit status: 1.

## Example 3

```
$ kixob sample3.txt
kixob: document 3: ok (ndjson guard)
```

Exit status: 0.


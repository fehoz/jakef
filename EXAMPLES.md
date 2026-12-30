# wowuq examples

Worked examples for wowuq: each one shows a small input with a subnet guard problem and the exact report it produces.

## Example 1

```
$ wowuq sample1.txt
wowuq: record 1: ok (subnet guard)
```

Exit status: 0.

## Example 2

```
$ wowuq sample2.txt
wowuq: record 2: warn (subnet guard)
```

Exit status: 1.

## Example 3

```
$ wowuq sample3.txt
wowuq: record 3: fix (subnet guard)
```

Exit status: 1.


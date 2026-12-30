# toroc examples

Worked examples for toroc: each one shows a small input with a etag diff problem and the exact report it produces.

## Example 1

```
$ toroc sample1.txt
toroc: digest 1: fix (etag diff)
```

Exit status: 1.

## Example 2

```
$ toroc sample2.txt
toroc: digest 2: fix (etag diff)
```

Exit status: 1.

## Example 3

```
$ toroc sample3.txt
toroc: digest 3: warn (etag diff)
```

Exit status: 1.


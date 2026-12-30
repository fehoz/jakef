# tuguw examples

Worked examples for tuguw: each one shows a small input with a ipv4 count problem and the exact report it produces.

## Example 1

```
$ tuguw sample1.txt
tuguw: record 1: ok (ipv4 count)
```

Exit status: 0.

## Example 2

```
$ tuguw sample2.txt
tuguw: record 2: fix (ipv4 count)
```

Exit status: 1.

## Example 3

```
$ tuguw sample3.txt
tuguw: record 3: warn (ipv4 count)
```

Exit status: 1.


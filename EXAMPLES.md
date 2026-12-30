# qekas examples

Worked examples for qekas: each one shows a small input with a sha1 guard problem and the exact report it produces.

## Example 1

```
$ qekas sample1.txt
qekas: digest 1: fix (sha1 guard)
```

Exit status: 1.

## Example 2

```
$ qekas sample2.txt
qekas: digest 2: fix (sha1 guard)
```

Exit status: 1.

## Example 3

```
$ qekas sample3.txt
qekas: digest 3: ok (sha1 guard)
```

Exit status: 0.


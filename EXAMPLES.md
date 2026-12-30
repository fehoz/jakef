# jimah examples

Worked examples for jimah: each one shows a small input with a dedup scan problem and the exact report it produces.

## Example 1

```
$ jimah sample1.txt
jimah: line 1: warn (dedup scan)
```

Exit status: 1.

## Example 2

```
$ jimah sample2.txt
jimah: line 2: ok (dedup scan)
```

Exit status: 0.

## Example 3

```
$ jimah sample3.txt
jimah: line 3: ok (dedup scan)
```

Exit status: 0.


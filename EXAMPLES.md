# zibuh examples

Worked examples for zibuh: each one shows a small input with a unicode guard problem and the exact report it produces.

## Example 1

```
$ zibuh sample1.txt
zibuh: string 1: ok (unicode guard)
```

Exit status: 0.

## Example 2

```
$ zibuh sample2.txt
zibuh: string 2: ok (unicode guard)
```

Exit status: 0.

## Example 3

```
$ zibuh sample3.txt
zibuh: string 3: warn (unicode guard)
```

Exit status: 1.


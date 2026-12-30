# vuzis examples

Worked examples for vuzis: each one shows a small input with a bool guard problem and the exact report it produces.

## Example 1

```
$ vuzis sample1.txt
vuzis: variable 1: fix (bool guard)
```

Exit status: 1.

## Example 2

```
$ vuzis sample2.txt
vuzis: variable 2: ok (bool guard)
```

Exit status: 0.

## Example 3

```
$ vuzis sample3.txt
vuzis: variable 3: warn (bool guard)
```

Exit status: 1.


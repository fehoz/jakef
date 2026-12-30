# zidap examples

Worked examples for zidap: each one shows a small input with a err score problem and the exact report it produces.

## Example 1

```
$ zidap sample1.txt
zidap: line 1: ok (err score)
```

Exit status: 0.

## Example 2

```
$ zidap sample2.txt
zidap: line 2: fix (err score)
```

Exit status: 1.

## Example 3

```
$ zidap sample3.txt
zidap: line 3: fix (err score)
```

Exit status: 1.


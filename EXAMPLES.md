# vumeg examples

Worked examples for vumeg: each one shows a small input with a gzip audit problem and the exact report it produces.

## Example 1

```
$ vumeg sample1.txt
vumeg: request 1: warn (gzip audit)
```

Exit status: 1.

## Example 2

```
$ vumeg sample2.txt
vumeg: request 2: fix (gzip audit)
```

Exit status: 1.

## Example 3

```
$ vumeg sample3.txt
vumeg: request 3: warn (gzip audit)
```

Exit status: 1.


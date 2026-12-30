# cixud examples

Worked examples for cixud: each one shows a small input with a etag report problem and the exact report it produces.

## Example 1

```
$ cixud sample1.txt
cixud: digest 1: warn (etag report)
```

Exit status: 1.

## Example 2

```
$ cixud sample2.txt
cixud: digest 2: ok (etag report)
```

Exit status: 0.

## Example 3

```
$ cixud sample3.txt
cixud: digest 3: fix (etag report)
```

Exit status: 1.


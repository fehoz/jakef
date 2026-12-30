# hotet examples

Worked examples for hotet: each one shows a small input with a etag summary problem and the exact report it produces.

## Example 1

```
$ hotet sample1.txt
hotet: digest 1: fix (etag summary)
```

Exit status: 1.

## Example 2

```
$ hotet sample2.txt
hotet: digest 2: warn (etag summary)
```

Exit status: 1.

## Example 3

```
$ hotet sample3.txt
hotet: digest 3: ok (etag summary)
```

Exit status: 0.


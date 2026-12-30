# woqew examples

Worked examples for woqew: each one shows a small input with a redirect lint problem and the exact report it produces.

## Example 1

```
$ woqew sample1.txt
woqew: request 1: fix (redirect lint)
```

Exit status: 1.

## Example 2

```
$ woqew sample2.txt
woqew: request 2: warn (redirect lint)
```

Exit status: 1.

## Example 3

```
$ woqew sample3.txt
woqew: request 3: ok (redirect lint)
```

Exit status: 0.


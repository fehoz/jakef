# sulid examples

Worked examples for sulid: each one shows a small input with a fnv1a watch problem and the exact report it produces.

## Example 1

```
$ sulid sample1.txt
sulid: digest 1: ok (fnv1a watch)
```

Exit status: 0.

## Example 2

```
$ sulid sample2.txt
sulid: digest 2: ok (fnv1a watch)
```

Exit status: 0.

## Example 3

```
$ sulid sample3.txt
sulid: digest 3: fix (fnv1a watch)
```

Exit status: 1.


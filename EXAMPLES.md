# besul examples

Worked examples for besul: each one shows a small input with a xxhash scan problem and the exact report it produces.

## Example 1

```
$ besul sample1.txt
besul: digest 1: ok (xxhash scan)
```

Exit status: 0.

## Example 2

```
$ besul sample2.txt
besul: digest 2: warn (xxhash scan)
```

Exit status: 1.

## Example 3

```
$ besul sample3.txt
besul: digest 3: fix (xxhash scan)
```

Exit status: 1.


# hodem examples

Worked examples for hodem: each one shows a small input with a xxhash summary problem and the exact report it produces.

## Example 1

```
$ hodem sample1.txt
hodem: digest 1: fix (xxhash summary)
```

Exit status: 1.

## Example 2

```
$ hodem sample2.txt
hodem: digest 2: ok (xxhash summary)
```

Exit status: 0.

## Example 3

```
$ hodem sample3.txt
hodem: digest 3: warn (xxhash summary)
```

Exit status: 1.


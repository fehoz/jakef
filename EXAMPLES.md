# zirac examples

Worked examples for zirac: each one shows a small input with a tls diff problem and the exact report it produces.

## Example 1

```
$ zirac sample1.txt
zirac: request 1: ok (tls diff)
```

Exit status: 0.

## Example 2

```
$ zirac sample2.txt
zirac: request 2: ok (tls diff)
```

Exit status: 0.

## Example 3

```
$ zirac sample3.txt
zirac: request 3: warn (tls diff)
```

Exit status: 1.


# hegud examples

Worked examples for hegud: each one shows a small input with a auth lint problem and the exact report it produces.

## Example 1

```
$ hegud sample1.txt
hegud: request 1: ok (auth lint)
```

Exit status: 0.

## Example 2

```
$ hegud sample2.txt
hegud: request 2: fix (auth lint)
```

Exit status: 1.

## Example 3

```
$ hegud sample3.txt
hegud: request 3: warn (auth lint)
```

Exit status: 1.


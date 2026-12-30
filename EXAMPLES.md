# xeguc examples

Worked examples for xeguc: each one shows a small input with a keepalive scan problem and the exact report it produces.

## Example 1

```
$ xeguc sample1.txt
xeguc: request 1: warn (keepalive scan)
```

Exit status: 1.

## Example 2

```
$ xeguc sample2.txt
xeguc: request 2: ok (keepalive scan)
```

Exit status: 0.

## Example 3

```
$ xeguc sample3.txt
xeguc: request 3: fix (keepalive scan)
```

Exit status: 1.


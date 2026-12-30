# holav examples

Worked examples for holav: each one shows a small input with a keepalive fix problem and the exact report it produces.

## Example 1

```
$ holav sample1.txt
holav: request 1: warn (keepalive fix)
```

Exit status: 1.

## Example 2

```
$ holav sample2.txt
holav: request 2: fix (keepalive fix)
```

Exit status: 1.

## Example 3

```
$ holav sample3.txt
holav: request 3: ok (keepalive fix)
```

Exit status: 0.


# xajuw examples

Worked examples for xajuw: each one shows a small input with a merkle guard problem and the exact report it produces.

## Example 1

```
$ xajuw sample1.txt
xajuw: digest 1: fix (merkle guard)
```

Exit status: 1.

## Example 2

```
$ xajuw sample2.txt
xajuw: digest 2: ok (merkle guard)
```

Exit status: 0.

## Example 3

```
$ xajuw sample3.txt
xajuw: digest 3: warn (merkle guard)
```

Exit status: 1.


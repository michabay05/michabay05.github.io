---
title: "Hello, World"
description: "A placeholder first post showing prose, code, math and images."
date: 2026-12-17
draft: false
---

This is a placeholder post. Replace it with your own writing. Everything here is
plain Markdown with a little front matter at the top.

## Code

```python
def fib(n: int) -> int:
    a, b = 0, 1
    for _ in range(n):
        a, b = b, a + b
    return a

print([fib(i) for i in range(10)])
```

Inline code looks like `hugo server -D`.

## Math

Inline math uses single dollar signs: Euler's identity is $e^{i\pi} + 1 = 0$,
and $\sum_{k=1}^{n} k = n(n+1)/2$.

Display math uses double dollar signs:

$$
\int_{-\infty}^{\infty} e^{-x^2}\,dx = \sqrt{\pi}
$$

To write a literal dollar sign, escape it: this coffee cost \$4.

## Images

Put images next to a post by turning it into a folder
(`content/posts/my-post/index.md` + `my-post/figure.png`) and reference them with
`![alt text](figure.png)`.

> A blockquote, for good measure.

# Circle Wrap

A mathematically accurate SVG animation showing a fixed length of `pi/2` unwinding from a semicircle, to a quarter circle, to a straight horizontal line.

The invariant is:

```text
L = r theta = pi/2
```

Key states:

- Semicircle: `theta = pi`, `r = 1/2`, so `L = pi/2`
- Quarter circle: `theta = pi/2`, `r = 1`, so `L = pi/2`
- Straight line: segment length is exactly `pi/2`

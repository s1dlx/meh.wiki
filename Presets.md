We have the following presets available:

- `ALL_A`: all the weigths (included `base_alpha`) to `0`. This is the same of running with `-ba 0.0`
- `ALL_B`: same of above but setting all to `1.0`

If you are more adventurous, you can then use one of the following:

```
GRAD_V|GRAD_A|FLAT_25|FLAT_75|WRAP08|WRAP12|WRAP14|WRAP16|MID12_50|OUT07|OUT12|OUT12_5|RING08_SOFT|RING08_5|RING10_5|RING10_3|SMOOTHSTEP|REVERSE_SMOOTHSTEP|2SMOOTHSTEP|2R_SMOOTHSTEP|3SMOOTHSTEP|3R_SMOOTHSTEP|4SMOOTHSTEP|4R_SMOOTHSTEP|HALF_SMOOTHSTEP|HALF_R_SMOOTHSTEP|ONE_THIRD_SMOOTHSTEP|ONE_THIRD_R_SMOOTHSTEP|ONE_FOURTH_SMOOTHSTEP|ONE_FOURTH_R_SMOOTHSTEP|COSINE|REVERSE_COSINE|TRUE_CUBIC_HERMITE|TRUE_REVERSE_CUBIC_HERMITE|FAKE_CUBIC_HERMITE|FAKE_REVERSE_CUBIC_HERMITE
```

these have by default `base_alpha` set to `0.0` and the other block weights look like...

<img width="1162" alt="Screenshot 2023-06-12 at 13 47 01" src="https://github.com/s1dlx/meh/assets/125022075/e4ce2af4-627c-43ac-8263-3033712bc1a9">

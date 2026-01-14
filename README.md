# Why is yarn with pnp linker so slow?


## nodeLinker: pnp

```
> time yarn vitest --run test.test.ts

 RUN  v4.0.17 /code/rhinofi/yarn-pnp-speed-test

stdout | test.test.ts > hi
hi

 ✓ test.test.ts (1 test) 2ms
   ✓ hi 1ms

 Test Files  1 passed (1)
      Tests  1 passed (1)
   Start at  22:27:03
   Duration  252ms (transform 19ms, setup 0ms, import 32ms, tests 2ms, environment 0ms)


________________________________________________________
Executed in    1.76 secs    fish           external
   usr time    2.00 secs    0.69 millis    2.00 secs
   sys time    0.25 secs    1.05 millis    0.25 secs
```

## nodeLinker: node-modules

```
> time yarn vitest --run test.test.ts

 RUN  v4.0.17 /code/rhinofi/yarn-pnp-speed-test

stdout | test.test.ts > hi
hi

 ✓ test.test.ts (1 test) 2ms
   ✓ hi 1ms

 Test Files  1 passed (1)
      Tests  1 passed (1)
   Start at  22:28:35
   Duration  127ms (transform 19ms, setup 0ms, import 28ms, tests 2ms, environment 0ms)


________________________________________________________
Executed in  751.65 millis    fish           external
   usr time  737.37 millis    0.95 millis  736.42 millis
   sys time  128.54 millis    2.96 millis  125.58 millis
```



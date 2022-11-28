http4s version: 0.23.16

Intel i5 12400f

Memory 1GB

Warmup 60s

```
wrk -t10 -c200 -d60s "http://127.0.0.1:8080"
```

# 1 CPU

## cats-effect 3.3.14 (default)

```
Running 1m test @ http://127.0.0.1:8080
  10 threads and 200 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency    48.91ms   72.31ms   1.97s    96.26%
    Req/Sec   476.83    197.56     1.33k    63.79%
  280471 requests in 1.00m, 41.19MB read
  Socket errors: connect 0, read 0, write 0, timeout 120
Requests/sec:   4668.92
Transfer/sec:    702.16KB
```

## cats-effect 3.5-01f5b3a

```
Running 1m test @ http://127.0.0.1:8080
  10 threads and 200 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency    47.49ms   80.56ms   1.95s    96.31%
    Req/Sec   537.60    272.74     1.64k    59.61%
  316534 requests in 1.00m, 46.49MB read
  Socket errors: connect 0, read 0, write 0, timeout 83
Requests/sec:   5268.39
Transfer/sec:    792.32KB
```

# 2 CPUs

## cats-effect 3.3.14 (default)

```
Running 1m test @ http://127.0.0.1:8080
  10 threads and 200 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency    21.19ms   72.88ms   1.84s    99.18%
    Req/Sec     1.35k   241.78     3.44k    81.80%
  795981 requests in 1.00m, 116.90MB read
  Socket errors: connect 0, read 0, write 0, timeout 65
Requests/sec:  13259.46
Transfer/sec:      1.95MB
```

## cats-effect 3.5-01f5b3a

```
Running 1m test @ http://127.0.0.1:8080
  10 threads and 200 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency    19.45ms   88.53ms   1.74s    98.91%
    Req/Sec     1.82k   258.34     5.73k    85.57%
  1073122 requests in 1.00m, 157.60MB read
  Socket errors: connect 0, read 0, write 0, timeout 46
Requests/sec:  17878.73
Transfer/sec:      2.63MB
```

# 3 CPUs

## cats-effect 3.3.14 (default)

```
Running 1m test @ http://127.0.0.1:8080
  10 threads and 200 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency    21.08ms   90.82ms   1.63s    98.73%
    Req/Sec     1.87k   483.86    10.15k    91.21%
  1107020 requests in 1.00m, 162.58MB read
Requests/sec:  18442.37
Transfer/sec:      2.71MB
```

## cats-effect 3.5-01f5b3a

```
Running 1m test @ http://127.0.0.1:8080
  10 threads and 200 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency    19.27ms   91.53ms   1.62s    97.25%
    Req/Sec     2.95k   532.59     7.63k    90.58%
  1715513 requests in 1.00m, 251.95MB read
Requests/sec:  28580.64
Transfer/sec:      4.20MB
```

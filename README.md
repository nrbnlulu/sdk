### Expose JSON value accessors through `dart_api_dl.h`

Let native plugins normalize Dart maps and lists without serializing an entire response. This patch exports 20 existing scalar, list and map functions through the DL table and bumps its minor version to 9. It adds no reflective field access.

In Shalom, Rust walks Dart values on the owning isolate, retains immutable leaves with persistent handles, and shares one result across equivalent watchers. With 10,000 items and 10 watchers, median write-to-last-watcher latency fell from **3,031 to 290 ms**. The p95 longest isolate timer gap rose from **126 to 144 ms**. These are end-to-end cache results on the prototype SDK, not an isolated FFI speedup (Linux rlutter profile; 3 runs × 20 updates).

![Changed-write delivery time](dart-sdk-json-benchmark.png)

[Raw measurements](profile-results.json) · [Related SDK discussion](https://github.com/dart-lang/sdk/issues/47250)

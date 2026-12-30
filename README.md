# metrics

`hirsel.ai/metrics@1` collects counters, gauges and classic histograms and
reads and writes Prometheus Text 0.0.4 and OpenMetrics 1.0.0. It depends
only on `std@1` and needs no authority. The caller owns the registry and
decides when to observe and where to send the text.

Install from GitHub with `hirsel add github:hirsel-lang/metrics --as metrics`.

## Record and expose a counter

```hirsel
@test
fn requests() -> Result[(), ()] {
    let mut r = metrics.registry.new()
    let requests = result.unwrap(
        metrics.registry.register_counter(mut r, "requests", "Requests", None),
    )
    result.unwrap(metrics.registry.inc(mut r, requests, [("method", "GET")], 1.0))
    let text = metrics.expfmt.scrape_openmetrics(mut r)
    let parsed = result.unwrap(metrics.expfmt.parse_text(text))
    assert(metrics.expfmt.encode_openmetrics(parsed) == text)
    Ok(())
}
```

```text
# HELP requests Requests
# TYPE requests counter
requests_total{method="GET"} 1.0
# EOF
```

## Registry

* `register_counter`, `register_gauge` and `register_histogram` take a mutable
  registry, name, help text and optional unit. A unit must match the end of
  the base name, as in `delay_seconds` and `Some("seconds")`. A counter can
  be registered and updated with or without the trailing `_total`.
  Registration reserves derived sample names and rejects duplicates.
* Registering returns a handle, `Family[Counter]`, `Family[Gauge]` or
  `Family[Histogram]`. `inc` takes a counter, `add` and `set` a gauge and
  `observe` a histogram, so the wrong operation does not compile. Each takes
  the mutable registry, the handle, a list of label pairs and an `f64`.
  Each label set starts at zero on first update. Counters accept nonnegative
  increments, gauges any value and histograms finite observations. A failed
  operation leaves the registry unchanged.
* `series` finds or adds one label set and returns a `Series` handle.
  `inc_at`, `add_at`, `set_at` and `observe_at` record through it without
  looking at labels. Hold one wherever the labels are known in advance.
* A handle fits the registry that made it, and any other that registered the
  same families, and for a `Series` added the same label sets, in the same
  order. Any other registry refuses it with `ForeignHandle`.
* Labels may come in any order and always find the same series. Labels in name
  order are found fastest, because others are copied and sorted first.
* A lookup compares at most two stored label sets, even if somebody chooses
  labels whose hashes collide. Every distinct label set is kept for the life of
  the registry, so do not use unbounded values such as user or request
  identifiers as labels.
* A registry is `send`: for concurrent updates let one task own it and send it
  messages.
* The final argument to `register_histogram` is a strictly increasing list
  of finite inclusive upper bounds. The registry adds the cumulative
  `+Inf` bucket. Use `linear_buckets(start, width, count)`,
  `exponential_buckets(start, factor, count)` or `http_buckets()` for the
  standard HTTP latency bounds in seconds (5 ms through 10 s).
* `families` returns a copy of all families in lexicographic family and
  label-set order. Each `MetricFamily` has metadata and a list of points. Match
  a point's reading on `Total(Counter)`, `Level(Gauge)`,
  `Distribution(Histogram)` or `Untyped(f64)`. Each histogram has cumulative
  buckets, an exact unsigned count and an optional sum. It takes the registry
  as `mut` to sort the series added since the last read. To write text, use
  `scrape_prometheus` or `scrape_openmetrics`, which need no copy.

## Validation

`validate.metric_name` accepts `[a-zA-Z_:][a-zA-Z0-9_:]*`.
`validate.label_name` accepts `[a-zA-Z_][a-zA-Z0-9_]*`.
Its second argument and that of `canonical_labels` explicitly opt in to
reserved `__` names. The registry and parser reject them. Duplicate keys
are errors even if both values agree. Histograms reserve `le`.
`escape_label` escapes backslashes, double quotes and line feeds.

## Text codecs

`expfmt.scrape_prometheus` and `expfmt.scrape_openmetrics` write a registry.
`expfmt.encode_prometheus` and `expfmt.encode_openmetrics` write ordered
families, such as those from the parser, in the same way. Prometheus uses
the counter suffix on metadata and samples. OpenMetrics uses it on samples,
includes units and ends with `# EOF`. For histograms with negative bounds
or a negative sum, OpenMetrics omits the sum and count as a pair. The
`+Inf` bucket still reports the count.

`expfmt.parse_text` detects OpenMetrics by the final `# EOF` line.
`parse_openmetrics` requires that marker. Other lines must end in LF.
Both accept escaped UTF-8 labels and optional timestamps. Prometheus input
may also hold comments and blank lines, which OpenMetrics does not allow. Prometheus timestamps are signed 64-bit milliseconds.
OpenMetrics seconds retain fractional precision and must also fit in
signed milliseconds, truncating toward zero for Prometheus. Scalar values
use binary64. Histogram counts use unsigned 64-bit integers.

The parser accepts a single snapshot with one point per label set.
Histogram components must agree on timestamp and include a cumulative
`+Inf` bucket. The reader validates and discards OpenMetrics exemplars on
counter totals and histogram buckets. Their label names and decoded values
together may contain at most 128 Unicode code points. Additional metric
types, creation-time samples and quoted metric names are outside this subset.
An unknown escape is an error in Prometheus text and is kept as written in
OpenMetrics. The parser reports a `ParseError` with a one-based `line` and a
`problem`. Limits are 1 MiB per input, 16,384 lines, 16 KiB per line,
2,048 families and 128 labels per sample including `le`.

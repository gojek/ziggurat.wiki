# Ziggurat Release Notes

## Features added in 3.1.0
 1. Support for Opentracing, where default implementation is Jaeger
 2. JSON messages can be consumed using JSON middleware
 3. Provides a `report-histogram` alias for `report-time` method
 4. Reintroduces the older metrics format. Ziggurat now pushes metrics in both formats (older and Prometheus like). This makes this release backward compatible with 2.x.x for metrics.

## Features added in 3.0.0


1. Updates Kafka streams 1.1.1 -> 2.1.0
2. Changes metrics format
3. Instead of having service name and topic in the metric name, everything is now added to tags
4. Middlewares, which can be used to deserialize the messages
5. Handler-fn will now receive the message as a byte array
6. Channel-fns will now receive the message as a byte array
7. Deadset-get API will now get serialized messages
8. Auto-generated Java APIs for Ziggurat’s public interfaces
9. Dependency simplification
10. Removes dependency overrides.


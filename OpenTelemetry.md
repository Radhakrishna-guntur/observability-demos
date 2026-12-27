Open telemetry?
===============

What is observability?
Observability is the ability to figure out what is happening inside a complex system—like a cloud app or distributed network—just by looking at the data it sends out

if a application is running, it must be running inside a process consuming resources like disk, cpu and memory. application emits some data like metrics, logs and traces. we can understand what is happening inside the system by understanding these metrics, logs and traces..

ability to figure out what is happening inside a system by looking the data it is givng to us. we store this data. we can run visulaisation, analysis, alerting, feed to AI, etc..
Metrics
Logs     -> everything is timestamp based signals
Traces

What is opentelemetry?

Otel is open source project that collects telemetry from applications for observability
CNCF project, 2nd most popular project after kubernetes

Dynatrace -> A single platform for observability

metrics collection agent
logs collection agent
traces collection agent
can be a single agent

we need to implement vendor libraries in our code...library calls these collection agents sending telemetry. collection agent push data to platform/storage

If we dont use opentelemetry we end up using multiple agents and code changes if we want to another vendor

1. API and SDK for each language (nodejs, java, python, go, etc.)
import libraries
2. OTLP -> application sends the data to collector through OTLP protocol
3. collector receives the telemetry data, process, forwards to some vendor.

otel is the industry to collect telemetry data. backend can be anything

* a single standars for all signals like metrics logs and traces. since all follows same standars we can corelate/integrate them..
* otel auto instrumentation, without any extra code our application can create telemetry data. it does have manual instrumentation also we can extend that.

trace -> a single request entering into our system and response back to client
		every request gets one trace_id
span -> each step is called
frontend -> backend -> mysql
--------trace_id-------------
----------span---------------
--span-1----span-2---span-3--
-child-span-

child-span will have its parent span id, trace_id

auto instrumentation adds trace_id, span_id, starting, ending, adding trace_id to the logs automatically..
if there are any business logic, we need to manual instrumentation. developers use the span API, to start the span, end the span, etc.

alloy is also opentelemetry collector implementation, it can send logs to loki or anyother backend...

alloy is an agent reading the logs as daemonset in eks nodes, filtering the logs, sending the logs to bakend loki/splunk/dynatrace..

alloy can collect traces also, filter them and send to tempo/jager/dynatrace etc..

alloy can collect metrics also, and then send to prometheus

prometheus metrics are already following the standards, kubernetes itself implementing prometheus. kubernetes has exporters already so prometheus can collect these metrics in pull basis periodically...

we use tempo as traces storage which has S3 backend. we can have query language traceQL. prometheus can pull tempo metrics and then create alerts

What is observability pipeline?

pipeline is nothing starting from producing the telemetry, sending as batches to collector from SDK, receiving, processing and exporting to backend, visualation, analysing, alerting is called observability pipeline

Alloy is our observability pipeline implementation.

promQL
logQL
traceQL

every application usually writes logs to stdout
traces needs some code, that is called instrumentation

prometheus can scrape alloy, grafana, tempo,

alert manager is different componet from prometheus. any body can send alert to alertmanager

rules -> prometheus, loki, tempo/jaeger

logQL -> Rules will evaluate and then if something goes wrong it sends alert to alertmanager

samples, collection, processing and then exporting

Metrics -> Something went wrong
Logs -> Why it went wrong
Traces -> Where it went wrong

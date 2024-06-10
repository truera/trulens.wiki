The goal of this work is the integration of OTEL conventions, sdk, and api into _TruLens-Eval_. Before enumerating the benefits of this goal, we need to review _OpenTelemetry_ and its features.

## What is _OpenTelemetry_ (OTEL)?

OTEL is a complex ecosystem of open-source (part of Cloud Native Foundations) designs and tools supporting observability in software systems. Observability here means the process of logging a systems inputs, outputs, or other relevant behaviour in support of debugging, monitoring, other goals. Aspects of OTEL relevant to this work:

- [Tracing API](https://opentelemetry.io/docs/specs/otel/trace/api/) -- a language agnostic specification of recording computations ("_tracing_") and the format of records ("_spans_").

- Python API. Specification of the above Tracing API in python. This includes some data definitions but is mostly composed of abstract classes. 

- Python SDK. Implementations of some of the API specifications for observing python programs. Parts of these implementations can be directly incorporated into _TruLens-Eval_ and in some cases as replacements for functionality currently present in the library.

  - Exporter

  - 

- [Semantic Conventions](https://github.com/open-telemetry/semantic-conventions). 

- [Semantic Conventions for Generative AI systems](https://github.com/open-telemetry/semantic-conventions/tree/main/docs/gen-ai).

- __(Relevance TBD)__ [Metrics](https://opentelemetry.io/docs/concepts/signals/metrics/). OTEL also features metrics as part of its design. While this resembles feedback functions to some degree, it refers to results of run-time observations which may not be applicable to feedback functions due to their cost and latency. Feedback in _TruLens-Eval_ are, in the general case, meant to be evaluated after and independently of an app's normal operation. For these reasons, use of metrics as part of this integrations work is uncertain.

## Benefits of integrations

- Allow use of the large ecosystem of OTEL-based tools and therefore support integration into existing workflows. (non-LLM) Observability workflows are likely already based on OTEL. _TruLens-Eval_-produced Spans (and possibly feedback function results) could be exported to tools such as Prometheus via [Exporters](https://opentelemetry.io/ecosystem/registry/?component=exporter&language=python). This first and easy step towards LLM observability could serve as an introduction to the wider set of _TruLens-Eval_ capabilities.

- Integrate information recorded by OTEL compatible tools into _TruLens-Eval_ and its feedback functions. Presenting _TruLens-Eval_-relevant _Spans_ alongside/including/or as part of Spans recorded by OTEL or other OTEL-compatible tools will give the user additional context of their app's behaviour. See [OTEL Instrumentation Registry for Python](https://opentelemetry.io/ecosystem/registry/?language=python&component=instrumentation) for a list of python libraries having an OTEL instrumentation. Also note [automatic instrumentation](https://opentelemetry.io/docs/languages/python/automatic/) utility included in OTEL for python.

- Expand reach of observability across processes and networks. OTEL [Propagators](https://opentelemetry.io/docs/languages/python/propagation/) allow for spans information to be transmitted across process and network boundaries to integrate information from remote computations.

- Guide technical approaches to observability. Presently TruLens-Eval features instrumentation and recording implemented with techniques laden with significant tech-debt (see [TruLens-Eval Tech-Debt](https://www.trulens.org/trulens_eval/contributing/techdebt/)). Adopting standard approaches exemplified by OTEL can be expected to reduce this debt and make all aspects of TruLens-Eval more robust, more debuggable, and more extensible.

- Guide standards (i.e. OTEL Semantic Convention (for GenAI)).

## Sub-Goals and Tasks

Task 1. Transform and categorize pre-recorded Records to spans.
  
  PR: [feature/traces](https://github.com/truera/trulens/pull/1118).

Task 2. Recording to uncategorized spans.

  PR: [piotrm/record_as_spans](https://github.com/truera/trulens/pull/1168).

Task 3. Integrate the two work streams.

  
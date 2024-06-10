# TruLens-Eval/OpenTelemetry integrations

The goal of this work is the integration of OTEL conventions, sdk, and api into TruLens-Eval. OTEL is a complex ecosystem supporting observability in software systems. We need to review aspects of OTEL relevant to this work:

## What is OpenTelemetry (OTEL)?

- [Tracing API](https://opentelemetry.io/docs/specs/otel/trace/api/). 

- Python API. Specification of the above Tracing API in python. This includes some data definitions but is mostly composed of abstract classes. 

- Python SDK. Implementations of some of the API specifications for observing python programs.

- [Semantic Conventions](https://github.com/open-telemetry/semantic-conventions). 

- [Semantic Conventions for Generative AI systems](https://github.com/open-telemetry/semantic-conventions/tree/main/docs/gen-ai).

## Goals

## Benefits of integrations

Allow use of large ecosystem of otel-based tools.

Guide technical approaches to observability.

Guide standards (i.e. otel semantic conventions for gen ai).

## Timelines

Task 1. Transform and categorize pre-recorded Records to spans.
  
  PR: [feature/traces](https://github.com/truera/trulens/pull/1118).

Task 2. Recording to uncategorized spans.

  PR: [piotrm/record_as_spans](https://github.com/truera/trulens/pull/1168).

Task 3. Integrate the two work streams.

  
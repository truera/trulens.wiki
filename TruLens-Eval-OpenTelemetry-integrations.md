The goal of this work is the integration of OTEL conventions, sdk, and api into _TruLens-Eval_. Before enumerating the benefits of this goal, we need to review _OpenTelemetry_ and its features.

## What is _OpenTelemetry_ (OTEL)?

OTEL is a complex ecosystem of open-source (part of Cloud Native Foundations) designs and tools supporting observability in software systems. Observability here means the process of logging a systems inputs, outputs, or other relevant behaviour in support of debugging, monitoring, other goals. Aspects of OTEL relevant to this work:

- [Tracing API](https://opentelemetry.io/docs/specs/otel/trace/api/) -- a language agnostic specification of recording computations ("_tracing_") and the format of records ("_spans_"). Some components of the specification closely correspond to components of _TruLens-Eval_:

  - Instrumentation concepts are identical in [OTEL](https://opentelemetry.io/docs/concepts/instrumentation/) and [_TruLens-Eval_](https://www.trulens.org/trulens_eval/tracking/instrumentation/).

  - [OTEL Span](https://opentelemetry.io/docs/specs/otel/trace/api/#span) <-> [RecordAppCall](https://www.trulens.org/trulens_eval/api/record/#trulens_eval.schema.record.RecordAppCall)

  - [OTEL Trace(r)](https://opentelemetry.io/docs/specs/otel/trace/api/#tracer) <-> [Record](https://www.trulens.org/trulens_eval/api/record/). Note that trace is not a data structure in OTEL but rather a term referring to a collection of Spans.

- [Python API](https://opentelemetry.io/docs/languages/python/). Specification of the above Tracing API in python. This includes some data definitions but is mostly composed of abstract classes. 

- [Python SDK](https://opentelemetry.io/docs/languages/python/). Implementations of some of the API specifications for observing python programs. Parts of these implementations can be directly incorporated into _TruLens-Eval_ and in some cases as replacements for functionality currently present in the library.

  A relevant component present in both the API and SDK is/are [Exporters](https://opentelemetry.io/docs/concepts/components/#exporters) which are tasked with _exporting_ spans to other tools.

- [Semantic Conventions](https://opentelemetry.io/docs/specs/semconv/) and [Semantic Conventions for Generative AI systems](https://opentelemetry.io/docs/specs/semconv/gen-ai/llm-spans/) describe common types of computations observed as _Spans_ and fields they are to populate to describe those computations. 

  Note that competing conventions for Span types and attributes exists like Arize's [OpenInference specs](https://github.com/Arize-ai/openinference/tree/main/spec).

- __(Relevance TBD)__ [Metrics](https://opentelemetry.io/docs/concepts/signals/metrics/). OTEL also features metrics as part of its design. While this resembles feedback functions to some degree, it refers to results of run-time observations which may not be applicable to feedback functions due to their cost and latency. Feedback in _TruLens-Eval_ are, in the general case, meant to be evaluated after and independently of an app's normal operation. For these reasons, use of metrics as part of this integrations work is uncertain.

- __(Relevance TBD)__ [Collector](https://opentelemetry.io/docs/collector/) -- Collectors receive, process, and export observation data (i.e. spans). It may be possible to implement _TruLens-Eval_'s database and feedback function evaluation as part of the standard collector or as a collector-like component compatible with the export API.

- __(Relevance TBD)__ [Logs](https://opentelemetry.io/docs/concepts/signals/logs/) -- Logs (previously termed in OTEL as _Events_) are typical unstructured logs that can be recorded alongside the more structured spans. The uses cases for logs is alike logs in python. While OTEL-compatibility may allow _TruLens-Eval_ to receive or export logs, it is a low priority feature and its integration is presently not planned.

See also [Open Telemetry Glossary](https://opentelemetry.io/docs/concepts/glossary/).

## Benefits of integrations

- __Benefit 1__ -- Allow use of the large ecosystem of OTEL-based tools and therefore support integration into existing workflows. (non-LLM) Observability workflows are likely already based on OTEL. _TruLens-Eval_-produced Spans (and possibly feedback function results) could be exported to tools such as Prometheus via [Exporters](https://opentelemetry.io/ecosystem/registry/?component=exporter&language=python). This first and easy step towards LLM observability could serve as an introduction to the wider set of _TruLens-Eval_ capabilities.

  - _Benefit 1.1_ -- Allow use of existing query languages for exploring Spans. See for example Prometheus' [PromQL](https://prometheus.io/docs/prometheus/latest/querying/basics/) and OpenSearch's [Dashboard Query Language](https://opensearch.org/docs/latest/dashboards/dql/).

- __Benefit 2__ -- Integrate information recorded by OTEL compatible tools into _TruLens-Eval_ and its feedback functions. Presenting _TruLens-Eval_-relevant _Spans_ alongside/including/or as part of Spans recorded by OTEL or other OTEL-compatible tools will give the user additional context of their app's behaviour. See [OTEL Instrumentation Registry for Python](https://opentelemetry.io/ecosystem/registry/?language=python&component=instrumentation) for a list of python libraries having an OTEL instrumentation. Also note [automatic instrumentation](https://opentelemetry.io/docs/languages/python/automatic/) utility included in OTEL for python. This additional behaviour could be a target of feedback functions.

- __Benefit 3__ -- Expand reach of observability across processes and networks (termed _Distributing Tracing_). OTEL [Propagators](https://opentelemetry.io/docs/languages/python/propagation/) allow for spans information to be transmitted across process and network boundaries to integrate information from remote computations. LLM apps feature remote endpoint invocations heavily therefore this is expected to provide a big additional source of observability data and potentially feedback function targets.

- __Benefit 4__ -- Guide technical approaches to observability. Presently _TruLens-Eval_ features instrumentation and recording implemented with techniques laden with significant tech-debt (see [_TruLens-Eval_ Tech-Debt](https://www.trulens.org/trulens_eval/contributing/techdebt/)). Adopting standard approaches exemplified by OTEL can be expected to reduce this debt and make all aspects of _TruLens-Eval_ more robust, more debuggable, and more extensible.

- __Benefit 5__ -- Guide standards (i.e. OTEL Semantic Convention (for GenAI)). OTEL semantic conventions feature guidance as to what is to be recorded as part of a Span under various common types of computations and under which labels these pieces of data are to be recorded. Most relevant are the [Semantic Conventions for Generative AI systems](https://opentelemetry.io/docs/specs/semconv/gen-ai/) which describe aspects of LLM requests. While this OTEL project is in the experimental stage, keeping up with its designs will make _TruLens-Eval_-based tracing more semantically-meaningful to other tools. Further, these conventions can help guide the Span hierarchy/categorization in the library.

## Tracing Integration

We split OTEL integration into two related goals: integration of tracing methodology and integration of span standards. The tracing integration sub-goal is aimed at adopting OTEL language-specific methods for instrumenting and recording telemetry data. Examples of this methodology can be found in numerous packages from within the OTEL project and without. The relevant aspect of this methodology and differences between it and current _TruLens-Eval_ methodology include:

- Call stack walking (_TruLens-Eval_) vs. Context Variables (OTEL). OTEL instrumentation packages, at least the ones coming from within the OTEL project, do not rely on inspecting the call stack to collect the necessary information to create spans.

- No notion of main/root method call in OTEL. (TBD) OTEL features a global root trace instead. 

  ```python
  app1: Any # user's app
  app2: Any # another

  tru_app1: T < trulens_eval.App # trulens wrapper/recorder
  tru_app2: T < trulens_eval.App # another

  with tru_app1 as recorder1:
      _ = app1.invoke(...) # call span 1 -> root span 1 -> global root
      _ = app1.invoke(...) # call span 2 -> root span 2 -> global root

      _ = app2.invoke(...) # no spans recorded, not inside tru_app2 recording context

      with tru_app2 as recorder2
        _ = app.invoke(...) # call span 3 -> root span 3 -> global root
      # call span 3, root span 3 exported when tru_app2 recording context is closed

      _ = app1.invoke(...) # call span 4 -> root span 4 -> global root
  # call spans 1,2, 4, root spans 1, 2, 4 exported when tru_app1 recording context is closed

  # Note: whether or not global root span gets exported is determined by OTEL configuration
  # outside of _TruLens-Eval_. 
  ```

  The approach in this integration work is thus:

  - Context manager of App is used to delineate where recording/tracing should be enabled and when records/spans should be exported to downstream (database, feedback function evaluation, OTEL exporters). 

  - When creating a new span, if no _TruLens-Eval_-managed parent span exists, create a SpanRoot (see Data Integration below). Link the new span to SpanRoot as its parent. This corresponds to the creation of a new Record in the existing _TruLens-Eval_ tracing implementation. Note that an OTEL parent span is assumed to always exist and thus this SpanRoot is linked to the global parent to achieve __Benefit 1__.

  - Each instrumented method produces a SpanMethodCall whose parent is either the SpanRoot above or some other SpanMethodCall.

  - When the TruLens context manager exits, additional logic is invoked to process each SpanRoot in a manner that existing Records are processed (i.e. database outputs, feedback function evaluation or queuing).

- Typically static instrumentation in OTEL vs. dynamic in _TruLens-Eval_. That is, OTEL instrumentation is not aware of live objects/instances of a particular component type such as a Retriever component within an App. This information, however, is crucial in _TruLens-Eval_ for properly addressing feedback function inputs. Exceptions exists such as [FastAPI Instrumentation](https://opentelemetry-python-contrib.readthedocs.io/en/latest/_modules/opentelemetry/instrumentation/fastapi.html#FastAPIInstrumentor).

## Data (Span) Integration

OTEL stores telemetry primarily in a Span container with an open-ended set of attribute values. _TruLens-Eval_ stores similar information across [Records](https://www.trulens.org/trulens_eval/api/record/) which themselves contain [RecordAppCall](https://www.trulens.org/trulens_eval/api/record/#trulens_eval.schema.record.RecordAppCall) containers for each method invocation. 

### Span Organization

While OTEL does not offer a hierarchy or organization of spans (though note Semantic Conventions above), the use cases in _TruLens-Eval_ require the library to understand what a recorded computation or span corresponds to from among a collection of known tasks involved in implementations of common app components (see [_TruLens-Eval_ Glossary](https://www.trulens.org/trulens_eval/getting_started/core_concepts/#glossary). These understanding is both presented to the user and also as a foundation of evaluation using feedback functions. Each feedback function applies to components of different types. The current organization as included in the ongoing work in [feature/traces PR](https://github.com/truera/trulens/pull/1118) includes:

- OTSpan (OTEL compatibility layer)

  - Span

    - SpanUntyped

    - TransSpanRecord (temporary type during recording->tracing transition described in this work). Span associated with a [Record](https://www.trulens.org/trulens_eval/api/record/) and contains the existing [Record](https://www.trulens.org/trulens_eval/api/record/) container.

      - SpanMethodCall -- Span associated with a method call.

        - TransSpanRecordAppCall (temporary) -- Method call span whose contents is the existing [RecordAppCall](https://www.trulens.org/trulens_eval/api/record/#trulens_eval.schema.record.RecordAppCall) container.

          - SpanRoot

          - SpanTyped

            - SpanRetriever

            - SpanReranker

            - SpanLLM

            - SpanMemory

            - SpanEmbedding

            - SpanTool

            - SpanAgent

            - SpanTask

            - SpanOther

## Tasks

Two major tasks split the integration work into two avenues to stage changes to existing _TruLens-Eval_ instrumentation and records while preserving compatibility of the library with existing use cases.

- __Task 1__ -- OTEL-Compatible Tracing. Modify instrumentation and tracing to produce spans (and records for backwards compatibility) in a manner that matches OTEL-tracing in python. This will also realize __Benefit 4__.

  - _Sub Task 1.1_ -- Recording to uncategorized spans. In this task, the exiting Records and RecordAppCallMethod structures are conveyed by traced but uncategorized spans. These spans are then converted to [Records](https://www.trulens.org/trulens_eval/api/record/) for compatibility with users and the rest of the code base. This is part of the [piotrm/record_as_spans PR](https://github.com/truera/trulens/pull/1168).

  - _Sub Task 1.2_ -- Compatibility Checkpoint: Traces include OTEL Spans produced by other libraries. A relevant example is the [OTEL OpenAI instrumentor](https://github.com/cartermp/opentelemetry-instrument-openai-py).

  - _Sub Task 1.3_ -- Compatibility Checkpoint: Traces include OTEL Spans from across the network. TBD: Evaluation setup/tools.

- __Task 2__ -- OTEL-Compatible Spans and Span categorization. 

  - _Sub Task 2.1_ -- Categorize pre-recorded [Recorda](https://www.trulens.org/trulens_eval/api/record/) to Spans. This should realize __Benefit 5__. This is part of the [feature/traces PR](https://github.com/truera/trulens/pull/1118).

  - _Sub Task 2.2_ -- Spans for [TruCustomApps](https://www.trulens.org/trulens_eval/api/app/trucustom/) and custom instrumentation. One approach for this is prototyped in [feature/traces PR](https://github.com/truera/trulens/pull/1118).

  - _Sub Task 2.3_ -- Compatibility Checkpoint: Traces exported via OTEL and operational in existing tools. The [OpenSearch for Trace analytics](https://opensearch.org/docs/latest/data-prepper/common-use-cases/trace-analytics/) pipeline may be used for evaluating this checkpoint.

- (__Task 1__, __Task 2__) -> __Task 3__ -- Integrate Tasks 1 and 2 into one coherent system with no [Record](https://www.trulens.org/trulens_eval/api/record/) intermediary. That is, trace computations via OTEL-compatible methodology directly into OTEL-compatible Spans. 

  - _Sub Task 3.2_ -- Direct OTEL-compatible tracing to OTEL-compatible Spans.

  - _Sub Task 3.3_ -- Categorization of Spans. Note that categorization is intentionally separated from the above sub tasks as categorization may involve computational effort that might otherwise burden the instrumented apps.

- (TBD, __Task 3__) -> __Task 4__. Compatibility with [Record](https://www.trulens.org/trulens_eval/api/record/), [RecordAppCall](https://www.trulens.org/trulens_eval/api/record/#trulens_eval.schema.record.RecordAppCall). The use of the existing data structures post-integration is to be determined. Conversions for backwards compatibility may be necessary to limit negative impact on existing users.

- (TBD, __Task 3__) -> __Task 5__. Feedback functions as Metrics. 

### Timeline

- 2024-06-07

  - _Sub Task 2.2_ ([TruCustomApp](https://www.trulens.org/trulens_eval/api/app/trucustom/) -> OTEL Span)

- 2024-06-15

  - _Sub Task 1.1_ (OTEL-like Tracing)

  - _Sub Task 2.1_ ([Record](https://www.trulens.org/trulens_eval/api/record/) -> Span Categories)

- 2024-06-22

  - _Sub Task 1.2_ (OTEL Spans -> _TruLens-Eval_)

  - _Sub Task 2.3_ (_TruLens-Eval_ Spans -> OTEL tools)

- 2024-06-29

  - _Sub Task 1.3_ (OTEL Spans --> Network --> _TruLens-Eval_)

  - __Task 1__

- 2024-?-?

  - __Task 2__

  - __Task 3__

  - __Task 4__

  - __Task 5__


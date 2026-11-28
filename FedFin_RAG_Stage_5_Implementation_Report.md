# FedFin-RAG --- Stage 5 Implementation Report

**Project:** FedFin-RAG: Federated Financial Fraud Detection with
Evidence-Grounded Retrieval-Augmented Response Recommendations\
**Stage:** 5 --- Knowledge-Base Governance, Ingestion, Validation
Evidence, Retrieval, Generation and Evaluation\
**Package version:** 5.0.6\
**Implementation date:** 28 November 2026\
**Execution environment:** Google Colab, Python 3.13.x, NVIDIA Tesla T4
(14.56 GB reported GPU memory; CUDA available)\
**Status:** Stage 5 software pipeline runners passed; real-model and
human-quality evaluation remain outstanding.

------------------------------------------------------------------------

## 1. Executive summary

Stage 5 implements an evidence-grounded RAG layer around the previously
developed PaySim federated fraud-detection pipeline. Its purpose is to
prepare a governed knowledge base, construct validation-only evidence
packets from fraud-model outputs, retrieve relevant source passages,
generate structured response recommendations with citations, and
evaluate the resulting pipeline.

The Stage 5.0.6 package was executed in Google Colab. The reported
runners for Stages 5.0 through 5.5 returned `PASS`. The final artifact
inspection confirmed that the knowledge base, six stage reports, and
evaluation report were generated.

The current real-data knowledge base contains **one approved source
(NIST SP 800-61 Rev. 3), 82 chunks, and no manually reviewed or rejected
chunks**. Stage 5.2 generated **336 validation evidence packets**. Stage
5.4 generated **336 structured records**, but the configured generation
backend was `mock-llm:faithful`, not a real language model. Stage 5.3
used a non-semantic vector representation (`backend_recorded: numpy`,
`embedder_is_semantic: false`) alongside BM25. Consequently, the PASS
results establish implementation and configured software checks; they do
not establish real-LLM quality, semantic retrieval quality, or
operational banking effectiveness.

Human evaluation metrics were correctly reported as `NOT_EVALUATED`
because human labels were not supplied. The Stage 5.5 runner passing
means its reporting and validation checks passed, not that human RAG
quality was measured.

------------------------------------------------------------------------

## 2. Objectives and scope

Stage 5 was designed to provide a traceable RAG workflow with the
following objectives:

1.  Govern candidate knowledge sources and require explicit approval and
    licence-evidence checks before ingestion.
2.  Ingest approved PDF sources into a provenance-preserving chunked
    knowledge base.
3.  Construct evidence packets using **validation data only**, with
    verified row alignment and without test-set components.
4.  Retrieve source passages using the configured hybrid retrieval
    workflow.
5.  Produce structured response records with supporting citations,
    verification metadata, uncertainty and abstention handling.
6.  Evaluate software-level validity, retrieval and generation outputs,
    and report human evaluation as unavailable when annotation data is
    missing.

Stage 5 is a research prototype. It is not a production banking decision
system, a legal-advice system, or proof that a transaction is
fraudulent. Model scores are model outputs and must not be interpreted
as proof of fraud.

------------------------------------------------------------------------

## 3. Relationship to Stages 1--4

Stage 5 consumes artifacts from the earlier FedFin-RAG stages. Those
stages were treated as read-only inputs during the Stage 5.2
validation-evidence workflow.

### 3.1 Dataset context

The underlying dataset is PaySim, a synthetic mobile-money transaction
simulator dataset. The full dataset contains:

-   6,362,620 transactions
-   8,213 fraud-labelled transactions
-   6,354,407 non-fraud transactions
-   Fraud prevalence of approximately 0.1291%
-   Approximate class imbalance of 773.7:1

The Stage 1 row-balanced chronological split recorded:

  Split               Rows   Fraud rows   Fraud prevalence
  ------------ ----------- ------------ ------------------
  Train          4,463,587        3,643          0.081616%
  Validation       943,289          560          0.059367%
  Test             955,744        4,010          0.419568%

The test prevalence is approximately 5.14 times the training prevalence,
indicating temporal distribution shift. Stage 5.2 was configured to use
validation evidence only; the Stage 5.2 report explicitly checked that
no referenced path contained a `test` component.

### 3.2 Federated learning and ablation context

Earlier stages developed five simulated non-IID clients and compared
centralized, local and federated baselines, followed by feature
ablations. These are simulated clients, not real financial institutions.
Earlier PaySim results were exceptionally strong, but the feature
`oldbalanceOrg == amount` is a known dataset-specific shortcut
candidate. It captured a very large proportion of fraud examples in the
dataset and may explain much of the near-perfect classification
performance.

Therefore, Stage 5 response generation must not imply that these scores
demonstrate real-world bank fraud-detection performance. Results should
be described as experiments on synthetic PaySim data.

------------------------------------------------------------------------

## 4. Stage 5 architecture and implementation

The implementation is divided into six modules.

  -----------------------------------------------------------------------
  Module                  Responsibility          Reported status
  ----------------------- ----------------------- -----------------------
  5.0                     Source governance and   PASS
                          manifest validation     

  5.1                     PDF ingestion,          PASS
                          extraction, chunking    
                          and provenance          

  5.2                     Validation-only         PASS
                          evidence packet         
                          preparation and row     
                          mapping                 

  5.3                     Hybrid retrieval and    PASS
                          index validation        

  5.4                     Structured RAG          PASS
                          generation, citations   
                          and verification        

  5.5                     Evaluation report       PASS
                          generation and          
                          metric-scope validation 
  -----------------------------------------------------------------------

### 4.1 Stage 5.0 --- Source governance

The governance module validates the source manifest, checks source
approval and licence-evidence state, and prevents unapproved or blocked
sources from entering the knowledge base.

The final Stage 5.0 report records:

-   17 manifest records.
-   One source recorded as approved in the manifest summary.
-   Twelve candidate records.
-   Four excluded records.
-   Three checks, with zero failures.

The report also records two warnings:

-   **RBI-01** had user approval recognised, but remained blocked
    because its licence verification was only `SUMMARY_ONLY`. The actual
    licence text must be inspected and recorded as `TEXT_INSPECTED`
    before ingestion.
-   **FIU-04** lacked the `applies_to_entities` field required for
    approval.

These warnings are intentional governance outcomes, not ingestion
successes. RBI-01 was not ingested.

### 4.2 Stage 5.1 --- PDF ingestion and knowledge-base construction

The approved source ingested in this run was:

**NIST Special Publication 800-61 Revision 3 --- Incident Response
Recommendations and Considerations for Cybersecurity Risk Management**

The locally inspected PDF had:

-   48 pages
-   File size: 1,040,566 bytes
-   SHA-256:
    `e5593d6bb85daecec7e8d9549400c7b3473bcc3f06e469c82218073afa7fba2d`

The NIST publication notice states that the publication may be used by
nongovernmental organizations on a voluntary basis and is not subject to
copyright in the United States, while requesting attribution. The
project retained NIST and author attribution and recorded the caveat
that separately credited third-party material and external co-author
rights must not be assumed to be cleared by the general notice. The PDF
and extracted corpus are retained for local academic research use and
are not to be redistributed.

The Stage 5.1 report records:

  Check                                            Result
  ------------------------------------------------ --------
  Chunks present                                   82
  Unique chunk IDs                                 PASS
  Complete chunk provenance                        82/82
  Valid page numbers                               PASS
  Text hashes correct                              PASS
  Chunk IDs recomputable                           PASS
  Chunks from approved source with matching hash   PASS
  No empty chunk text                              PASS
  Knowledge-base fingerprint matches               PASS
  Source unchanged since ingestion                 PASS
  Manual-review sources excluded                   PASS

No duplicate chunks were dropped. The ingestion report records zero
manual-review items and zero duplicate drops.

The resulting knowledge-base fingerprint is:

`0fbc394b8f94271b0ce73c7b849320d0ebb3c2f041d453e1b9355e38ec9b37be`

The KB manifest lists only `NIST-01` and records the matching PDF hash.

### 4.3 Stage 5.2 --- Validation-only evidence preparation

Stage 5.2 prepared **336 evidence packets** from model predictions and
validation data. The report records ten checks and zero failures.

The checks include:

-   Unique case IDs.
-   Packet hashes.
-   No labels or identifiers in the packets.
-   Validation-only path references.
-   No `test` component in referenced paths.
-   Mapping verified for every model.
-   Sidecar mapping with a Stage 1 row-alignment attestation.
-   Unique prediction IDs matched to sidecar IDs.
-   One shared alignment proof across all models.
-   Required provenance and limitations.

The row-alignment method was recorded as
`stage1_ordered_digest_attestation`. The report shows the
prediction-order/sidecar corroboration flag as true for all 28 model
configurations.

**Interpretation and limitation:** this is a lineage- and ordering-based
attestation supported by the Stage 1 source construction and hashes. It
is not a separate independent proof that every feature value in every
row semantically belongs to the corresponding transaction ID. The report
itself notes that synthetic/mock runs do not establish anything about
real-data correctness. Stage 5.2 was configured for validation-only
evidence and did not use test predictions.

### 4.4 Stage 5.3 --- Hybrid retrieval

Stage 5.3 validated the retrieval index against the knowledge-base
fingerprint and checked that:

-   There is one vector per chunk.
-   The configured embedder matches the index metadata.
-   Vectors contain finite values.
-   Chunks are retrievable under the current Stage 5.2 scenario filters.
-   BM25 self-retrieval sanity passed for 5 out of 5 tested examples.

Recorded retrieval configuration/results:

-   82 vectors.
-   Backend recorded as `numpy`.
-   Fresh cache.
-   `embedder_is_semantic: false`.
-   All 82 chunks were classified as `GENERAL`.

The report explains that chunks whose scenarios are only `UNASSESSED`
are never retrieved, while the available `GENERAL` chunks pass the
configured eligibility check.

**Important limitation:** the vector representation is not a semantic
embedding model. The BM25 self-retrieval check is a basic sanity test;
it does not measure recall@k, precision@k, nDCG, MRR, or relevance
against human-labelled queries. The current PASS must not be described
as proof of high-quality semantic retrieval.

### 4.5 Stage 5.4 --- Structured RAG generation and verification

Stage 5.4 generated **336 structured records**. Its nine checks passed,
including:

-   Required output fields present.
-   Valid verification statuses.
-   Supporting citation IDs exist in the knowledge base.
-   Abstained records contain no recommendations.
-   No backend failures.
-   Required disclaimer present.
-   Model assessment does not assert fraud.
-   Verified records contain no invalid citations.

The report records:

-   Backend: `mock-llm:faithful`
-   `any_mock: true`
-   336 records with status `VERIFIED`
-   Zero context-overflow cases
-   Verification enabled
-   Verification method: `lexical_coverage_and_numeric_match_proxy`
-   `is_semantic_entailment_verifier: false`

Reported Stage 5.4 latency:

  Component           Mean      Median         p95
  ------------ ----------- ----------- -----------
  Retrieval       3.319 ms    2.814 ms    6.865 ms
  Generation      8.426 ms    7.384 ms   16.657 ms
  End-to-end     12.043 ms   10.433 ms   24.962 ms

These are measurements for the configured mock/software pipeline and
must not be presented as real-LLM inference latency or production
latency.

The evaluation report also contains a separate `rag_full` latency
summary. That summary reports mean end-to-end latency of 26.141 ms,
median 22.726 ms and p95 43.147 ms for 336 cases. Because the report
contains multiple latency summaries, the exact evaluation arm and
measurement context must be retained when quoting any latency figure; do
not combine these figures or treat them as a real-model benchmark.

The verifier checks lexical coverage and numeric matches. It is not a
semantic entailment verifier. A `VERIFIED` status therefore means that
the configured proxy checks passed; it does not establish that the cited
passage logically entails every generated recommendation.

### 4.6 Stage 5.5 --- Evaluation

Stage 5.5 processed 336 cases and validated that:

-   A scope note is present.
-   No NaN or infinity values are reported.
-   The software-test flag is set when a mock backend is used.
-   Cohen's kappa is only reported when human labels exist.
-   Missing labels are reported as `NOT_EVALUATED`.
-   Evaluation is non-empty.
-   Ablation arms are present.
-   Retrieval arms are present.

The Stage 5.5 report records eight checks and zero failures. It does
not, by itself, establish human-rated RAG quality.

The evaluation report includes automated proxy metrics for the
`rag_full` arm:

  Automated proxy metric                       Reported value
  ------------------------------------------ ----------------
  Structured output validity                             1.00
  Citation completeness (automatic)                      1.00
  Citation correctness (automatic proxy)                 1.00
  Evidence faithfulness (automatic proxy)                1.00
  Unsupported claim rate (automatic proxy)               0.00
  Abstention rate                                        0.00

All 336 records had `VERIFIED` status. These are software/proxy results
produced with a mock backend and a lexical/numeric verifier. They are
not independent human judgements or proof of factual correctness.

Human metrics were reported as:

-   Human abstention accuracy: `NOT_EVALUATED`
-   Human citation correctness: `NOT_EVALUATED`
-   Human evidence faithfulness: `NOT_EVALUATED`
-   Human recommendation relevance: `NOT_EVALUATED`
-   Human unsupported claim rate: `NOT_EVALUATED`

Human evaluation remains future work and requires an annotation set with
documented criteria and adjudication.

------------------------------------------------------------------------

## 5. Consolidated execution results

The reported stage summaries are:

  Stage                        Checks   Failed Status
  -------------------------- -------- -------- ----------
  5.0 Governance                    3        0 PASS
  5.1 Ingestion                    12        0 PASS
  5.2 Evidence preparation         10        0 PASS
  5.3 Retrieval                     6        0 PASS
  5.4 Generation                    9        0 PASS
  5.5 Evaluation                    8        0 PASS
  **Total**                    **48**    **0** **PASS**

The total above is the sum of the checks shown in the six stage reports
supplied for this audit. It is not a substitute for the separate package
test suite or package audit.

### Main generated artifacts

The inspected workspace contained:

``` text
Stage_05_RAG_Integration/
├── kb/
│   ├── chunks.jsonl
│   ├── duplicates_dropped.json
│   ├── ingestion_report.json
│   ├── kb_manifest.json
│   └── stage_fingerprint.json
├── reports/
│   ├── stage_5_0_report.json
│   ├── stage_5_1_report.json
│   ├── stage_5_2_report.json
│   ├── stage_5_2_sidecar_build.json
│   ├── stage_5_3_report.json
│   ├── stage_5_4_report.json
│   ├── stage_5_5_report.json
│   ├── prediction_schema_report.json
│   └── row_order_record_report.json
└── evaluation/
    └── evaluation_report.json
```

The `outputs/` directory was not present in the inspected workspace. The
generated artifacts listed above were present. The full evaluation
report was approximately 7 MB.

------------------------------------------------------------------------

## 6. Governance and source limitations

Only NIST-01 was ingested in the inspected run.

RBI-01 remains user-approved but blocked because its licence
verification is still `SUMMARY_ONLY`. It must not be described as part
of the knowledge base. No other candidate or blocked sources should be
implied to have been ingested.

The current corpus is therefore narrow: one NIST incident-response
publication. NIST SP 800-61 Rev. 3 provides cybersecurity
incident-response guidance; it is not a comprehensive banking fraud
regulation corpus. The current corpus does not provide broad coverage of
banking fraud controls, payment-system regulation, jurisdiction-specific
obligations, or all PaySim transaction scenarios.

The Stage 5.0 warnings should remain visible in the final research
record. Do not silently bypass source-governance gates to expand the
corpus.

------------------------------------------------------------------------

## 7. Research limitations and threats to validity

### 7.1 Synthetic dataset

PaySim is synthetic. Results cannot be directly generalised to real bank
transactions, real fraud patterns, or production fraud operations.

### 7.2 Dataset shortcut risk

The sender-balance equality feature (`oldbalanceOrg == amount`) is
strongly associated with fraud in this simulated dataset. The
near-perfect classification metrics from earlier stages may reflect
simulator-specific shortcuts. Further tests should include feature
removal, alternative datasets, temporal robustness checks and
independent validation.

### 7.3 Simulated federated clients

The five clients represent simulated partitions, not independent banks.
The experiments do not establish performance under real institutional
data governance, network, privacy or operational constraints.

### 7.4 Retrieval quality

The current vector representation is non-semantic. BM25 self-retrieval
sanity checks do not establish retrieval relevance. A semantic embedding
model and a human-labelled retrieval query set are needed.

### 7.5 Mock generation

The current 336 generated records came from `mock-llm:faithful`. No real
local LLM inference was performed in this run. The generation output and
latency cannot be used as evidence of real-LLM quality or performance.

### 7.6 Verification strength

The verifier uses lexical coverage and numeric matching rather than
semantic entailment. A citation can exist and pass these checks while
still failing to support the meaning of a recommendation. Human review
or a separately validated entailment assessment is required.

### 7.7 Missing human annotations

Human citation correctness, evidence faithfulness, recommendation
relevance, unsupported-claim rate and abstention accuracy remain
`NOT_EVALUATED`. The automated proxy metrics must not be reported as
human evaluation.

### 7.8 Single corpus and limited applicability

Only one NIST document was ingested. All 82 chunks are tagged `GENERAL`.
Applicability to specific banking entities, payment scenarios or
jurisdictional requirements has not been established.

------------------------------------------------------------------------

## 8. Work required for full scientific evaluation

The implementation milestone is complete, but the following experiments
are required before claiming a fully evaluated RAG system:

1.  **Semantic retrieval:** configure a real embedding model, preserve
    model/version metadata, and evaluate against human-labelled queries
    and relevant chunk IDs.
2.  **Real LLM generation:** configure and run a real local model on the
    available Colab GPU; record model name, revision, quantisation,
    prompts, inference settings, failures, memory and latency.
3.  **Human annotation:** create a documented annotation guide and label
    a representative sample of outputs for citation correctness,
    faithfulness, recommendation relevance, unsupported claims and
    abstention.
4.  **Retrieval ablation:** compare BM25, dense retrieval and hybrid
    retrieval using the same queries, qrels and evaluation protocol.
5.  **Generation ablation:** compare retrieval/context settings and
    verification modes while keeping the evaluation set fixed.
6.  **Robustness and safety:** test irrelevant queries, insufficient
    evidence, conflicting passages, prompt injection, out-of-scope
    entity types and abstention behaviour.
7.  **Reproducibility:** preserve configurations, random seeds, package
    version, source hashes, model revisions, run logs and immutable
    result artifacts.
8.  **Corpus expansion:** add further regulatory or technical sources
    only after their licensing, currency, attribution and applicability
    gates are satisfied.

These experiments should be conducted in a separate experiment output
directory. The successful Stage 5.0.6 software-validation artifacts
should be preserved as the baseline and not overwritten.

------------------------------------------------------------------------

## 9. Conclusion

Stage 5.0.6 successfully executed the six-module FedFin-RAG RAG workflow
against the current project workspace. The reported stage checks total
48 PASS and zero failures. The workflow ingested one approved NIST
source into an 82-chunk provenance-preserving knowledge base, generated
336 validation-only evidence packets, passed the configured retrieval
checks, generated 336 structured mock-LLM records, and produced an
evaluation report that correctly marked missing human metrics as
`NOT_EVALUATED`.

The correct conclusion is that **the Stage 5 software pipeline has been
implemented and its configured integration checks have passed**. The
current results do not yet demonstrate semantic retrieval effectiveness,
real-LLM generation quality, human-rated evidence faithfulness, or
production banking performance. Those remain the next research
milestones.

------------------------------------------------------------------------

## 10. Reproducibility record

  --------------------------------------------------------------------------------------------------------
  Item                                Recorded value
  ----------------------------------- --------------------------------------------------------------------
  Stage 5 package                     5.0.6

  Execution date                      28 November 2026

  Runtime                             Google Colab

  GPU observed during subsequent      NVIDIA Tesla T4
  environment check                   

  CUDA available                      True

  GPU memory reported                 14.56 GB

  Ingested source                     NIST-01

  Source PDF pages                    48

  Source PDF size                     1,040,566 bytes

  Source PDF SHA-256                  `e5593d6bb85daecec7e8d9549400c7b3473bcc3f06e469c82218073afa7fba2d`

  Knowledge-base chunks               82

  Knowledge-base fingerprint          `0fbc394b8f94271b0ce73c7b849320d0ebb3c2f041d453e1b9355e38ec9b37be`

  Validation evidence packets         336

  Generated records                   336

  Generation backend                  `mock-llm:faithful`

  Semantic embedder                   No

  Human evaluation                    Not evaluated
  --------------------------------------------------------------------------------------------------------

**Reporting note:** This report is based on the Colab outputs and report
excerpts supplied during the Stage 5 audit. It does not independently
re-execute the pipeline or inspect every record in the 7 MB evaluation
JSON. Any additional numerical claims should be checked against the
preserved raw reports before publication.

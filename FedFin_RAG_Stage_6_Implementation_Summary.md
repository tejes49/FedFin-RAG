# FedFin-RAG --- Stage 6 Implementation Summary

**Stage:** 6 --- Real-Model Experiments, Evaluation and Reproducibility
Audit\
**Package version:** 6.0.1\
**Execution date:** 28 November 2026\
**Final audit:** PASS\
**Workspace:** `Stage_06_Real_Model_Experiments/`

## 1. Objective

Stage 6 replaces the Stage 5 mock components with real pretrained
components and evaluates the retrieval-augmented response pipeline. It
integrates a semantic embedding model, FAISS dense retrieval, a local
instruction-tuned language model, retrieval benchmarking, controlled
ablations, evaluation tooling and a reproducible final report.

Stages 1--5 were treated as read-only inputs. Stage 6 used the approved
NIST-01 knowledge source and validation-only evidence packets. No Stage
1--4 test data was used for the Stage 6 evidence workflow.

## 2. Stage-by-stage implementation

  -----------------------------------------------------------------------
  Stage                   Implementation          Result
  ----------------------- ----------------------- -----------------------
  6.0                     Workspace               PASS
                          initialization, input   
                          integrity, hashes,      
                          source governance       
                          checks and read-only    
                          safeguards              

  6.1                     Real                    PASS --- REAL_MODEL
                          Sentence-Transformers   
                          embeddings and FAISS    
                          dense index             

  6.2                     Local Qwen instruction  PASS --- REAL_MODEL
                          model integration and   
                          structured generation   
                          smoke tests             

  6.3                     BM25, dense FAISS and   PASS --- REAL_MODEL
                          hybrid retrieval        
                          benchmark execution     

  6.4                     Blinded                 PASS --- NO_MODEL
                          human-annotation sheet  
                          preparation and         
                          evaluation pipeline     
                          checks                  

  6.5                     Five-arm RAG ablation   PASS --- REAL_MODEL
                          and performance         
                          experiments             

  6.6                     Final report generation PASS --- NO_MODEL
                          and reproducibility     
                          audit                   
  -----------------------------------------------------------------------

## 3. Real model integration

### Semantic embeddings --- Stage 6.1

-   Model: `sentence-transformers/all-MiniLM-L6-v2`
-   Embeddings generated for 82 knowledge-base chunks.
-   Embedding dimension: 384.
-   FAISS index built, persisted and reloaded.
-   82/82 index self-retrieval sanity checks passed.

The self-retrieval check verifies index construction and lookup
integrity. It is not a human relevance benchmark.

### Local language model --- Stage 6.2

-   Model: `Qwen/Qwen2.5-3B-Instruct`
-   Loaded using 4-bit bitsandbytes NF4 quantization.
-   Three smoke generations completed successfully.
-   JSON validity: 3/3.
-   Mean smoke-generation latency: approximately 36.57 seconds.

The response verifier uses exact citation metadata checks and
lexical/numeric proxies with heuristic contradiction checks. It does not
establish semantic entailment.

## 4. Retrieval benchmark --- Stage 6.3

Three retrieval strategies were executed over 20 development queries:

1.  BM25 lexical retrieval
2.  Dense FAISS retrieval
3.  Hybrid reciprocal-rank fusion (RRF)

A pooled candidate set of 181 passages was created for annotation. Human
relevance judgments were not supplied during this run; therefore
retrieval-quality metrics remain `NOT_EVALUATED`.

Warm mean retrieval latency recorded by the experiment:

  Strategy     Mean latency
  ---------- --------------
  BM25             0.784 ms
  Dense           43.994 ms
  Hybrid          19.749 ms

Dense and hybrid timings include query embedding. These are measurements
from the recorded Colab/Tesla T4 environment and should not be
generalized to other hardware.

## 5. RAG ablation --- Stage 6.5

Five experimental arms were executed with 12 cases per arm, for 60/60
successful generations.

  ------------------------------------------------------------------------------
  Arm         Configuration   Mean end-to-end      Mechanical            Lexical
                                      latency        citation   unsupported-item
                                                     validity              proxy
  ----------- --------------- --------------- --------------- ------------------
  E1          BM25 + LLM              33.05 s          75.00%             56.94%

  E2          Dense + LLM             43.28 s         100.00%              7.92%

  E3          Hybrid + LLM            38.36 s          58.33%             69.44%

  E4          Hybrid without          18.78 s   Not evaluated            100.00%
              citation                                        
              instructions                                    

  E5          Hybrid without          10.02 s   Not evaluated      Not evaluated
              evidence                                        
  ------------------------------------------------------------------------------

**Interpretation:** E2 had the strongest recorded automated proxy
results in this 12-case-per-arm experiment. E3 did not outperform E2 on
these proxies. These results are exploratory and do not establish
semantic faithfulness or human-perceived answer quality. E4 and E5 are
controlled ablations, not deployable configurations.

All arms had 100% JSON validity and 100% generation success in the
recorded run. All 60 responses abstained; abstention appropriateness
still requires human judgment.

## 6. Human evaluation preparation --- Stage 6.4

-   A blinded 60-row response annotation sheet was generated.
-   Required ordinal dimensions: citation correctness, evidence
    faithfulness, recommendation relevance, actionability, clarity and
    safety.
-   Required binary labels: citation correctness, faithfulness,
    unsupported claim presence and abstention appropriateness.
-   The annotation pipeline and sheet-integrity checks passed.

No completed human annotations were present at the time of the final
report. Consequently, human RAG quality and inter-annotator agreement
remain `NOT_EVALUATED`. Retrieval relevance judgments were also pending.
No human labels were fabricated.

## 7. Final report and reproducibility audit --- Stage 6.6

Stage 6.6 generated:

`outputs/final_reports/FedFin_RAG_Stage_6_Final_Experimental_Report.md`

The Stage 6.6 audit report recorded:

-   Status: `PASS`
-   Evidence type: `NO_MODEL`
-   Checks passed: 2/2
-   Failed checks: 0
-   Errors: 0
-   Warnings: 0
-   Report sections: 22
-   Audit problems: none
-   Stage statuses 6.0--6.5: PASS

The two audit checks confirmed that the final report was written and
that its 22 sections passed the report audit, including honesty-marker
and forbidden-claim wording checks. Stage 6.6 is a report-generation and
audit stage; `NO_MODEL` is expected.

**Final experiment ID:** `6.6-e688358adf-20261128T162754036625Z`\
**Configuration hash:**
`e688358adfa5b479253fe9dcdaabb28332b61e279ec6212e7f6a67492513d240`

## 8. Limitations and reporting safeguards

1.  **Synthetic data:** PaySim is a synthetic transaction simulator.
    Results do not demonstrate performance on real bank transaction
    data.
2.  **Shortcut risk:** Earlier stages identified strong
    simulator-specific balance-feature signals. This limits claims about
    generalizable fraud detection.
3.  **Small knowledge base:** Stage 6 used one approved source, NIST-01,
    containing 82 chunks. Retrieval findings are therefore narrow.
4.  **Human evaluation pending:** The 60 response annotations and
    retrieval relevance judgments were not completed. Human quality
    metrics and inter-annotator agreement must not be reported as
    measured.
5.  **Proxy verification:** Citation validity and lexical support
    metrics are automated proxies, not semantic entailment judgments.
6.  **Ablation sample size:** Each arm contained only 12 cases.
    Comparisons are exploratory and should not be presented as
    conclusive.
7.  **Model licensing:** Verify the applicable model licences and usage
    terms before redistribution, deployment or use beyond the permitted
    research context. The Qwen model card's licence field was not a
    verified permissive licence.
8.  **No regulatory-compliance claim:** NIST guidance retrieval does not
    establish that the system is compliant with banking regulations or
    suitable for operational decisions.

## 9. Overall conclusion

Stage 6 implementation and execution are complete: real semantic
embeddings, FAISS indexing, local Qwen generation, three retrieval
strategies, five ablation arms, human-evaluation preparation and the
final reproducibility report were executed. The final Stage 6.6 audit
passed with 2/2 checks and no reported audit problems.

The project has reached an implementation milestone, not a fully
human-validated research-evaluation milestone. The next research step is
to complete genuine human relevance and response annotations if those
metrics are required, then prepare the paper with the limitations above
clearly stated.

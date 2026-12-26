# Evidence, dependence and evaluation

Use for dataset construction, model evaluation, scientific audits and claim review.

## Two relationship systems

Keep distinct:
1. **Derivation/provenance:** which source, transformation, tool, parameter set or observation produced a value?
2. **Validation dependence:** which constructs, positions, genes, participants, experiments, batches or homologous groups must remain together or be represented in uncertainty?

Sharing a reference assembly or predictor does not connect every sample into one statistical group. Different filenames, accessions, source IDs or exports do not establish independent data. Distinguish feature correlation, shared measurement, computational derivation and target leakage; they call for different remedies.

Record unknown relationships explicitly and state which claim they limit. Do not solve target leakage merely by down-weighting a feature.

## Identity and units

Follow existing project conventions. Relevant identities can include source accessions and versions, content hashes, reference/annotation, coordinate and allele conventions, assay context, experimental units, native tool parameters, transformations and frozen split rules.

Preserve one-to-many mappings, ambiguous records and exclusion reasons. Report the flow from observations to paired objects, correlation groups, experimental units and external sources. Do not label any one count the effective sample size without a model that justifies it.

Keep experiment specification identity separate from attempt identity. If results are content-addressed, include all outcome-relevant identities or bind them by verified references: code, data, reference resources, resolved configuration, parameters/model revision, environment and evaluation protocol. Recording a field in a manifest does not prove it participated in the identifier or execution.

## Linking participants, specimens and files

When linking assays or visits, keep participant, specimen, collection event and file/column identities distinct. Use authoritative crosswalks and documented exact identifiers. Preserve one-to-many mappings and conflicts; normalization or alias resolution needs a validated mapping, not resemblance, a filename or an assumed removable suffix. Keep missing specimen-specific visits unknown rather than borrowing another specimen's visit from the same participant.

State which level the evidence supports. Identifier linkage and file binding do not by themselves establish molecular identity, same-visit sampling, QC-passing counts or statistical independence. Whether visit alignment is required depends on the study design; unresolved linkage blocks only the analyses and claims that depend on it.

## Reproducing an existing method

Establish the requested match: a documented definition, a current re-execution, or proof of a historical run. Preserve the reference/annotation, coordinates, counting unit, filters, missing/zero conventions and aggregation order required by that match. Interpret command flags together with the tool version. If the user corrects the method, mark incompatible attempts as superseded, preserve their evidence, and proceed under the updated authorized contract.

Formula or table agreement can support a reconstruction; identifying the historically executed binary, parameters and per-value lineage requires bound run evidence. Report missing historical evidence explicitly. An approved current re-execution can proceed with its own version and receipt without certifying the historical execution.

For a requested reproduction from raw inputs, trace each reported result to the earliest input actually used in the new run. Identify any supplied intermediate and the steps it bypassed. Keep archived results as comparison targets. If a required input is unavailable or a method is disputed, record where reconstruction stops and which downstream calculations can still be checked.

Compare at the level the claim describes. For a selected set or paired analysis, check stable member and group keys, duplicates and exclusions as well as counts. Two sets can have equal size and different members. For numerical results, use the agreed units and comparison tolerance. Report what was recalculated, what agreed and what remains unresolved for each claim.

## Training exposure and holdout

For the fixed tool/model version, distinguish target-label exposure, construct or allele exposure, sequence/locus exposure, possible shared source pools and unknown membership. Apply exclusions or claims proportionately.

Fit transformations, filtering decisions, feature selection and method tuning only on permitted development data. Preserve the required groups across splits, including relevant cross-partition homology. Never call already-inspected test data a fresh independent test.

When an external tool's training set cannot be recovered, label uncertainty and perform the prespecified analysis that is still defensible. Do not invent membership or treat a broad public source pool as confirmed training exposure.

## Time-aware prediction and early warnings

For forecasting or early-warning evaluation, distinguish event time, first usable data/version time, prediction origin, target window, signal confirmation/delivery and action time. Build each input from information available at that origin, including release/aggregation delays and later revisions. A backfilled event or historical plot does not establish earlier availability. If availability is unknown, state the assumption and assess relevant delay sensitivity rather than certifying live timing.

Use chronological evaluation suited to deployment while preserving relevant entity groups. At each training cutoff, use labels already resolved and available; a sample's earlier timestamp alone is insufficient. Keep future outcomes for later scoring separate from information used to fit or predict. Fit transforms and thresholds only on permitted development history. Choose any gap or excluded boundary examples from target horizons, data delays and dependence; a fixed row gap is not a universal leakage fix.

Measure lead time from delivery or action availability as required by the objective, not from a plotted event timestamp. When implementing this behavior, check that withholding later records/revisions leaves earlier predictions unchanged.

See [TimeSeriesSplit](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.TimeSeriesSplit.html) for a chronological split mechanism, and [TradingView's repainting documentation](https://www.tradingview.com/pine-script-docs/concepts/repainting/) for concrete historical-display and confirmation-time pitfalls. Neither replaces task-specific availability evidence.

## Missing inputs and multiple outputs

Define each task's units, context, denominator and label origin. Distinguish predicting a native tool's output from predicting an experimental measurement. Success on the former does not validate the latter.

Use observed labels for the corresponding loss. Unfitted or unsupported tasks must remain unavailable or abstain, not return fabricated values. Include input masks and justified QC/context information without leaking target presence or values.

When hiding a source, remove equivalent and derived information, including REF/ALT/differences and all dependent descendants where relevant. Independently verify that target-equivalent transformations of the same measurement have not re-entered the inputs.

Evaluate complete inputs, prespecified missing-source combinations, natural unsupported contexts and abstention. Artificial masking does not represent every real missingness mechanism. Report errors and coverage together; a favorable intersection of successful predictions can conceal failures.

## Scope of statistical calibration

When a conclusion depends on calibration, bind that evidence to the estimand, population, measurement/label definition, dependence structure, preprocessing/fitting path and final decision rule. Material changes need the affected calibration; retain valid engineering and unaffected checks. Plan missing checks within the current authorization instead of automatically launching a large simulation.

Evaluate the final estimator, interval and decision as needed. A control mean near zero does not establish tail error or interval coverage. Component-level inflation cannot be multiplied into an aggregate error rate without its joint structure. Simulations must generate outcomes under the intended design and reproduce the relevant analysis steps. Resampling must respect dependence; justify exchangeability before label permutations.

Choose decision-relevant null, weak-signal/boundary and plausible misspecification scenarios. Report the relevant bias, coverage/error rates, power or precision, together with failed fits and Monte Carlo uncertainty. Strong-signal results or checks at a different parameter range support only their tested scope.

See [Morris, White and Crowther (2019)](https://doi.org/10.1002/sim.8086), sections 3 and 5, for simulation design and performance measures.

## Claims and independent checks

For each consequential claim, record evidence, allowed wording, stronger unsupported wording, contradictions, limitations and the next discriminating measurement.

Report uncertainty at the relevant dependent unit; technical reruns are not biological replication. Separate information gain from changed coverage, tool agreement from experimental validation, and association from mechanism.

Use independent reconstruction or comparison when a transform, migration or scientific gate needs it. Reusing the same algorithm or asking another model to agree is not automatically independent verification. Distinct models may help find problems; the conclusion must still be grounded in primary evidence and appropriate executable checks.

Useful standards and implementation references:
- [W3C PROV-DM](https://www.w3.org/TR/prov-dm/) for provenance concepts.
- [scikit-learn: common pitfalls](https://scikit-learn.org/stable/common_pitfalls.html) for preprocessing and leakage.
- [scikit-learn: grouped cross-validation](https://scikit-learn.org/stable/modules/cross_validation.html#cross-validation-iterators-for-grouped-data) for available grouped split mechanisms. Select a method appropriate to the study; a library splitter alone does not establish independence.

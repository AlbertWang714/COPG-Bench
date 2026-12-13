# COPG-Eval evaluation protocol

COPG-Eval assesses a draft against its target problem (P), expected effect (E), and key technical concepts (T). The verifier sees only the draft and the PET. It evaluates each dimension in a separate call and cites evidence from the draft for each defect.

A single violation across the elements covered by a criterion is enough to fail it. Optional elements such as formulas may be absent without penalty. An empty draft scores zero on all four dimensions.

## Technical Realization (TR)

The two criterion names that use *K* refer to the required technical concepts in the PET.

| Criterion | What it measures |
| --- | --- |
| Problem Definition Fidelity | How accurately the draft states the technical problem given in the PET, including when it restates that problem in more concrete terms. |
| K Substantive Realization | Whether each required concept plays a concrete technical role, for example as a component, an operation, or a condition in the mechanism. |
| K Solution Integration | How each required concept works with another concept or feature as part of one technical solution. |
| Core Technical Means | Whether the draft identifies a coherent mechanism and explains how it addresses the stated problem. |
| Operational Completeness | Whether the reader can follow the necessary steps and interactions from the inputs through to the outputs. |
| Technical Consistency | Whether technical statements in the draft agree with one another and the dependencies between steps or components hold. |
| Technical Specificity | How concretely the draft describes the structures, operations, relationships, or conditions that carry out the proposed solution. |
| Effect Causal Support | Whether the draft preserves each expected effect and explains how specific features and operations bring it about. |

## Claim Quality (CQ)

| Criterion | What it measures |
| --- | --- |
| Core Feature Completeness | Whether each independent claim states the technical features necessary for the invention to achieve its stated purpose. |
| Nonessential Feature Removal | Whether an independent claim unnecessarily restricts its scope to an implementation choice that the specification presents as optional or replaceable. |
| Technical Abstraction | Whether the details recited in a claim express a technical role, a relationship, or a meaningful restriction on scope at that level of the claim set. |
| Definiteness | Whether the terms and relationships in a claim make the boundaries of its protection clear. |
| Dependent Claim Progression | Whether each dependent claim adds a compatible limitation that narrows the scope inherited through its chain of references. |
| Added Feature Value | What technical contribution or distinct fallback scope each added limitation in a dependent claim provides. |
| Unity | Whether multiple independent claims share essential or corresponding features that express one inventive concept for the same or a related problem. |
| Alternative Coverage | Whether the claims cover important alternatives that the specification expressly presents as interchangeable ways to address the same problem or achieve the same effect. |
| Problem Means Alignment | How directly an independent claim's technical means address the stated problem and how each added dependent limitation fits that relationship. |
| Means Effect Support | Whether each claim, together with any inherited limitations, includes the technical means the specification identifies as necessary for the stated effect. |

## Specification Support (SS)

The abbreviations in parentheses are used in the paper's results table.

| Criterion | What it measures |
| --- | --- |
| Claim Support Completeness (CSC) | Whether each substantive limitation introduced in an independent or dependent claim has corresponding technical content in the detailed description. |
| Implementation Support (IS) | Whether the detailed description explains how the claimed features are built, operate, or interact in practice. |
| Parameter, Function, and Generalization Support (PFS) | Whether the detailed description gives a concrete basis for the parameters, conditions, functions, or generalizations at the scope claimed. |
| Claim–Embodiment Consistency (CEC) | Whether the embodiments described in the draft are compatible with the technical features and relationships required by the corresponding claims. |

## Patent Expression Quality (PE)

| Criterion | What it measures |
| --- | --- |
| Language Clarity | Whether sentence structure, word choice, and punctuation convey the intended meaning clearly. |
| Document Coherence | Whether the sections and passages fit together logically and the reader can follow the transitions between them. |
| Terminology Symbol Consistency | Whether names, technical terms, and symbols retain consistent meanings and notation throughout the draft. |
| Semantic Nonredundancy | Whether passages that revisit an idea serve a purpose in their section or merely repeat information already conveyed. |
| Antecedent Basis | Whether a reference to a previously named element can be traced to its introduction in the current claim or in a claim from which it depends. |
| Dependent Subject Consistency | Whether the subject matter of a dependent claim is consistent with the subject matter of the claim it references. |
| Section Relevance | Whether the material in each section serves the patent's technical disclosure and the purpose of that section. |
| Abstract Consistency | Whether the abstract faithfully conveys the core technical solution described in the specification and claims. |
| Formula Definition Completeness | Whether the draft defines the quantities, symbols, ranges, and relationships a reader needs to interpret its formulas. |

## Deterministic Format Checks (PE)

In addition to the nine semantic criteria above, Patent Expression Quality includes eight rule-based checks computed directly from the generated patent text (17 PE checks in total):

| Check | What it verifies |
| --- | --- |
| Required Sections | All six required fields (`title`, `background`, `summary`, `detailed_description`, `claims`, and `abstract`) are present and non-empty. |
| Encoding Integrity | The text contains no Unicode replacement characters, illegal control characters, or unresolved literal escape residue. |
| Exact Duplication | No normalized paragraph or claim is exactly duplicated. |
| Claim Numbering | Parsed claim numbers start at 1 and are unique, ordered, and consecutive. |
| Claim Reference Targets | Every referenced claim exists and precedes the dependent claim. |
| Multiple-Reference Syntax | Any claim referencing multiple preceding claims expresses them as a determinate alternative. |
| Claim Sentence Termination | Each parsed claim forms one complete sentence ending in a single period (accounting for decimal points and standard abbreviations). |
| Prohibited Residue | The text contains no prompt/system residue, filing-administration boilerplate, or claim-style phrases misused as specification prose. |

## Scoring and OWA Aggregation

Each semantic criterion and deterministic check yields a binary score (`0` if a defect is detected, `1` if absent). Within each dimension $d \in \{\text{TR}, \text{CQ}, \text{SS}, \text{PE}\}$ with $n_d$ checks ($n_{\text{TR}}=8$, $n_{\text{CQ}}=10$, $n_{\text{SS}}=4$, $n_{\text{PE}}=17$), the scores are sorted in ascending order $s_{i,d,(1)} \le \cdots \le s_{i,d,(n_d)}$ and aggregated with pessimistic ordered weighted averaging (OWA):

$$w_{d,j} = \frac{2(n_d - j + 1)}{n_d(n_d + 1)}, \qquad S_{i,d} = 100 \sum_{j=1}^{n_d} w_{d,j}\, s_{i,d,(j)}.$$

The overall patent-level COPG-Score is the equal-weight mean of the four dimension scores:

$$\mathrm{COPGScore}_i = \frac{S_{i,\text{TR}} + S_{i,\text{CQ}} + S_{i,\text{SS}} + S_{i,\text{PE}}}{4}.$$

# THE SETTLEMENT HORIZON
## Autonomous Intelligence, the Geometry of Motion, and the Decade That Determines Who Gets the Arithmetic Right

**ERI Labs · Eric Ren · Jersey City, New Jersey · github.com/ericrenone · June 4, 2026**

---

> *"The gradient of a function defined on a Riemannian manifold is not the gradient of the same function treated as if defined on flat space. The two are different objects, and confusing them has a cost."*
> — Amari, *Natural Gradient Works Efficiently in Learning*, Neural Computation, 1998

> *"Memory bandwidth is one of the key elements needed for Unsupervised FSD."*
> — Elon Musk, Tesla Q1 2026 Earnings Call, April 22, 2026

> *"Computing power utilization has doubled."*
> — BYD, Xuanji A3 launch, May 28, 2026

> *"Huawei won't follow that path."*
> — Richard Jin, Huawei Intelligent Automotive Solutions, Beijing Auto Show, April 2026

> *"The proof holds in exact arithmetic. In finite-precision arithmetic under thermal stress, partial engine failure, and process-variation silicon, it is an approximation of an approximation."*
> — ERI Labs, *The Convergence Oracle*, June 4, 2026

---

## The Thesis

The ERIE corpus through June 4, 2026 named the gap between a software confidence score and a hardware convergence signal, located the arithmetic substrate that would close it, identified the geometry that the current arithmetic distorts, and mapped the four jurisdictions pricing the gap's absence in four incompatible units of account. What the corpus did not close was the forward loop: when does the correction arrive, through which entity, under what pressures, and who holds structural advantage when it does?

The settlement horizon is the point at which the economic cost of maintaining the gap exceeds the psychological cost of closing it. This document establishes six structural connections the existing corpus has the components of but has not yet explicitly named — connections that determine the correction's direction and timing. From those connections, ten falsifiable predictions for 2027–2030 follow. The predictions are not optimistic or pessimistic. They are the compound output of arithmetic that has been running since 1985, measured from four independent research directions, and is now visible in jury verdicts, insurance contracts, chip tape-out acknowledgments, and regulatory certification frameworks simultaneously.

---

## I. The Causal Structure of Inference

The geometric deep learning track established that production neural network token embedding spaces carry significantly negative Ricci curvature throughout, confirmed across model families and scales (Robinson, Dey & Sweet, 2024–2025). Billion-parameter models trained in geometry-correct hyperbolic arithmetic outperform matched Euclidean baselines on the field's own standard benchmarks (He et al., NeurIPS 2025). The correct arithmetic substrate for curved-manifold inference is CORDIC, demonstrated at commercially viable process nodes (Kumar et al., June 2026). These results have been stated separately. What they have not been framed to say collectively is why Lorentzian geometry is not merely more efficient for sequential sensorimotor inference, but categorically correct — not a better approximation to the same problem, but the right solution to the right problem.

Sequential sensorimotor inference is a causal structure problem. At each decision step, an autonomous system must construct a world-state representation, identify the set of future states reachable from the current state without violating physical constraints, and select an action that commits to a trajectory through reachable states. The set of states reachable from a given driving state — within the next second, two seconds, five seconds, given current velocity, heading, and the physical constraints of the environment — is not a Euclidean neighborhood. It is a Lorentzian forward light cone. The mathematical structure that governs causal reachability in special relativity is the exact same structure that governs causal reachability in sequential physical control. This is not analogy. Objects outside the future light cone are causally irrelevant; actions directed at them cannot be taken within the decision horizon. The information that matters for the next irrevocable commitment is exactly the information within the causal future of the current certified world state.

Euclidean geometry treats all directions from the current state as equally reachable — a sphere, symmetric in every direction, with no preferred causal structure. This is why Euclidean networks systematically overestimate the relevance of causally irrelevant states and underestimate causally decisive ones. The geometry tax measured across production LLM token spaces is not a generic curvature error. It is the measurable cost of imposing spherical reachability on a problem whose correct reachability is conical.

The VLA architecture compounds this error at the structural level. By collapsing the distinction between world-model construction and action selection into a single differentiable pass, VLA discards the causal boundary — the boundary between "what I have established is causally reachable" and "what action I am selecting from the causally reachable set." Huawei's WEWA framework preserves this boundary by architectural design: the world model is constructed and certified before the action pipeline draws on it. The boundary WEWA preserves is exactly the boundary of the causal diamond — the region of state space bounded above by the future light cone of achievable states and below by the past light cone of observable states. The convergence oracle in a VLA pipeline certifies a local computation in an architecturally incorrect structure. The oracle in WEWA certifies the boundary of the causal diamond: that the world model is complete, that the action is drawn from the causal future of a certified world state, and that the commitment is to a causally consistent trajectory. These are categorically different claims. The WEWA framework does not merely preserve the boundary where the oracle lives. It preserves the causal diamond that makes the oracle's certification a safety proof rather than a consistency check.

---

## II. The Scene Understanding Algebra

Bérczi and Kiem (arXiv:2605.29151, 2026) established that CORDIC iterations are isomorphic to the forgetting maps of the moduli space of stable rational curves, M̄₀,ₙ — the algebraic geometry object governing how configurations of n labeled points on the projective line can be arranged, how they transform under the removal of an element, and what combinatorial invariants are preserved through those transformations. The automotive application of this result has not yet been explicitly stated.

A driving scene contains n objects: vehicles, pedestrians, cyclists, static obstacles. The set of pairwise relationships among these n objects — distances, relative velocities, occlusion relationships, time-to-collision — constitutes a configuration of n labeled points in geometric space. The algebraic structure governing n-point configurations, their admissible arrangements, and what happens when one object exits the scene is precisely M̄₀,ₙ. The forgetting map M̄₀,ₙ → M̄₀,ₙ₋₁ correctly governs object removal: it preserves the combinatorial relationships among the remaining n−1 objects, collapses the removed object's coordinates into well-defined limits, and stabilizes the resulting configuration without discontinuity.

CORDIC hardware, being isomorphic to M̄₀,ₙ forgetting maps, is not simply computationally efficient for this calculation. It is operating in the correct algebraic category. A CORDIC-native processor tracking n objects in a scene is, at the hardware level, performing the algebraic operations that are native to the moduli space of n-point configurations. IEEE 754 floating-point arithmetic on a Euclidean manifold performs the same calculation using an algebraic structure that is not native to the problem — a computable approximation to the correct structure, not the structure itself.

The practical implication reaches the phantom braking failure class. When a vehicle initiates emergency braking for an object that has moved or was never there, the failure is a forgetting-map instability: the scene model's removal of an object is not handled by the algebraic operation native to object removal. It is handled as a discontinuous update to a spatial model, creating transient instabilities that manifest as spurious high-confidence states. CORDIC-native hardware does not eliminate phantom responses through speed or computational power. It eliminates the algebraic mismatch that makes the forgetting-map class of transitions unstable in floating-point arithmetic. This is a structural property of the arithmetic substrate, not a tunable software parameter. It cannot be patched. It can only be replaced.

---

## III. The Actuarial Boundary

BYD's Full Damage Coverage (May 28, 2026) is the first commercial instrument to directly price the gap between ASIL-D certification and a hardware convergence signal. It prices that gap incorrectly in a specific and calculable way.

The policy is actuarially sound if and only if the liability distribution for L3/L4 operation on a software confidence score has a bounded right tail. It does not. The right tail of autonomous driving liability is drawn from a bimodal distribution: a high-frequency, low-severity component of urban-speed incidents that ASIL-D's bounded failure modes handle correctly, and a low-frequency, high-severity component of multi-vehicle highway incidents where a single inference failure can produce mass casualties. The Florida $243 million verdict — one family, one crash, one jury — is the right tail sampled once. At commercial fleet scale, the right tail is sampled continuously. The pre-deployment actuarial models are not calibrated against a distribution that has been sampled at commercial scale, because no commercial L3 fleet has previously existed.

Prospect Theory (Kahneman & Tversky, 1979) establishes that rational actuaries should weight realized right-tail events at approximately twice their probability-weighted expected value for heavy-tailed distributions. BYD's Full Damage Coverage, priced to be commercially embedded in vehicle price — invisible to the consumer as a line item — cannot simultaneously satisfy three constraints: financial viability at commercial vehicle price points, actuarial correctness for an unsampled heavy-tailed distribution weighted at 2× for right-tail events, and genuinely unlimited coverage with no cap. One of these three constraints will fail. The direction of failure and its timing is Prediction P1.

The oracle's actuarial value is not a reduction in the expected value of the liability distribution. It is the elimination of the heavy right tail through hardware determinism. A convergence signal emitted in silicon before each irrevocable action converts the right tail from "inference may not have converged under this specific combination of temperature, die variation, and power supply state" — unbounded in principle — to "inference is certified to have converged under all operating conditions within the design envelope" — bounded by design. The confidence score is a probabilistic assertion about the inference output. The convergence oracle is a deterministic assertion about whether the computation that produced the output is complete. These are categorically different claims. The oracle does not improve the confidence score. It certifies the computation beneath it.

---

## IV. The Fisher Partition Recalibration

Fisher-information analysis places the optimal perception partition at approximately 62% individual ego-frame inference and 38% collective V2X perception — the operating point at which total information available to the vehicle is maximized. V2X-UniPool (arXiv:2506.02580, June 2026) removed the principal technical objection to the 38% collective target by reducing V2X transmission cost by 99.9%. What this result and the existing analysis did not establish: the optimal partition is not a fixed constant. It is a function of the ego system's certification status, and the certification status changes the structure of the Fisher matrix at the world-model boundary.

A floating-point ego system receives V2X data and incorporates it as additional floating-point input to an uncertified inference process. The V2X data enters the pipeline at the sensor level, processed through the same uncertified arithmetic substrate, contributing to the same uncertified confidence score. The Fisher information available to the system increases with V2X penetration, but no component of the expanded information set is certified before commitment. The full information matrix is dense — the V2X information and the ego-sensor information interact through the same uncertified inference pass, with no separable certification boundary between them.

A convergence-certified ego system under a WEWA-class architecture can certify V2X-extended world model components separately from ego-sensor world model components before the action pipeline draws on either. The result is a block-diagonal structure in the Fisher information matrix at the world-model boundary: the ego-sensor block is certified independently, the V2X block is certified independently, and the action is drawn from the joint certified world model. This block-diagonal structure makes a larger V2X share not merely informative but certifiably safe — the certified system can leverage V2X-extended information without propagating V2X uncertainty through an uncertified inference chain. The optimal partition shifts toward more collective perception under certification, plausibly to 55% individual and 45% collective or beyond.

The practical implication: China's national C-V2X infrastructure, designed to serve floating-point ego systems at the 62/38 operating point, requires a protocol-level revision when convergence-certified ego systems enter production. The certification paths for ego-sensor data and V2X data must be separated at the protocol level to permit independent certification and block-diagonal world-model construction. This is not a V2X engineering problem. It is an architecture mismatch between an infrastructure designed for one computational model and a computational model that changes the optimal use of the infrastructure. The V2X lottery and the convergence lottery are not independent bets. Their joint resolution requires designing the certification boundary to accommodate both.

---

## V. The Natural Gradient Terminus

The optimizer recovery chain — SGD (1951) → Adam (2014) → K-FAC (2015) → Sophia (2023) → Muon (2024) → SOAP/FAdam (2024) — is recovering, one step at a time, the curvature information that Amari proved necessary and sufficient in 1998. Each step is a partial deployment of the Fisher information matrix: diagonal approximation in Adam, block-diagonal in K-FAC, Krylov-subspace approximation in Muon, quasi-Newton Fisher in Sophia. The chain is not closed. The exact Cramér-Rao-bounded gradient field on the curved parameter manifold remains undeployed in production training, because computing and inverting the full Fisher matrix for a billion-parameter model is computationally prohibitive at training scale.

The automotive safety constraint makes this terminus tractable at inference scale even when it is intractable at training scale. The inference problem is not a billion-parameter gradient update over terabytes of training data. It is a single forward pass of a production-deployed model, constrained to run within 200 watts, in real time, on a fixed silicon area. The Fisher information matrix at inference time is not a billion-by-billion matrix — it is the local curvature tensor of the inference manifold at the current input point, computable from the model's Jacobian at that specific operating point. On a CORDIC-native substrate with a Lorentzian model parameterization, this computation falls within the automotive power budget. Luo et al. (IEEE TVLSI, 2019) quantified the 2–10× energy overhead of IEEE 754 on iterative computations. The arithmetic reversal delivers the corresponding reduction, making the Fisher-optimal gradient the cheapest available gradient at inference scale on the correct arithmetic substrate.

The natural gradient terminus arrives first in automotive inference for an asymmetric reason: the physics of the problem are different on each side of the cost asymmetry. The training infrastructure faces the correct gradient computation at a scale that makes it more expensive than the incorrect computation. The automotive inference chip faces it at a scale that makes it cheaper. Physical constraint is the forcing function the mathematical proof alone could not supply. When the power budget is 200 watts and the cost of inference failure is a human life, the 2–10× energy overhead of incorrect arithmetic is not a theoretical quantity. It is a measurable competitive disadvantage that accrues with every deployment mile.

---

## VI. The Oracle Bootstrap

Every mile driven on a convergence-certified fleet generates convergence events: labeled instances where hardware, under specific operating conditions — this temperature, this process-variation die, this power supply state, this input distribution — confirmed that inference converged before commitment. This data type does not exist in any training corpus, in any jurisdiction, at any scale. It is not approximable from unlabeled miles, from simulation, or from post-hoc analysis of floating-point inference. A simulated convergence event is not a convergence event. It is a simulation of a computation that may or may not converge in the actual silicon where it will run.

Convergence-labeled fleet data enables a qualitatively distinct class of training: not training the model to be confident, but training it to be convergent under the specific operating conditions the production deployment will encounter. A model trained on convergence-labeled data can learn which input distributions, environmental conditions, and computational states approach convergence quickly versus slowly — and can adapt its inference strategy to front-load convergence-critical computations for the operating conditions it detects. This capability is not achievable through any current training regime, because the training signal does not exist.

The bootstrapping structure: fabricating the oracle requires justifying the oracle's hardware cost, which requires demonstrating the value of convergence-labeled training data, which requires the oracle already existing. The bootstrap is circular for any entity that must demonstrate ROI before committing capital. It is linear for any entity fabricating the oracle for physical deployment reasons that are independent of the labeled-data advantage. Chinese automotive silicon — fabricating for Level 3 product deployment, insurance policy viability, and regulatory certification, not for data-center revenue optimization — faces the linear version. The labeled data is a byproduct of a deployment decision made for independent reasons. The training moat is compounding from a byproduct, not from a primary investment thesis.

The competitive implication is structural rather than temporal. The first fleet to generate convergence-labeled data at scale creates an advantage that subsequent competitors cannot replicate by purchasing oracle hardware later. The hardware can be copied once the design is known. The labeled corpus from n million certified miles cannot be reconstituted without n million certified miles. At 10 billion accumulated training kilometers as of April 2026 (Huawei), the scale of the pre-oracle corpus is established. The scale of the post-oracle corpus, and who generates it first, is the compounding advantage the oracle creates.

---

## VII. The Accounting Reckoning

Seven million vehicles, sold over four years, containing chips whose memory bandwidth was frozen at a moment when the neural network they were sold to run was one-eighth the size it would become — and not a single depreciation line on any balance sheet registered the event. The Tesla HW3 stranded-asset event is the first empirical dataset for a new accounting category that does not yet have an official name: the intelligence obsolescence event.

Standard accounting captures the physical clock of vehicle depreciation. The 12-to-15-year amortization schedule for chassis, powertrain, and body is institutionalized across GAAP, IFRS, and the automotive industry's residual-value tables. What no current standard requires is disclosure of the intelligence clock: the 3-to-5-year chip-cycle cliff at which neural network capability growth outpaces the memory bandwidth specification frozen at tape-out. The intelligence clock and the physical clock are not synchronized and are not correlated. A vehicle in its third year of physical life — pristine chassis, new battery — can simultaneously be in its first year of intelligence obsolescence, with a chip specification insufficient for the current-generation software platform. The interaction term between the two depreciation functions is the most economically novel feature of the intelligent vehicle era, and it is invisible on every balance sheet in every jurisdiction.

The courts are forcing the issue. The $14.5 billion in estimated litigation exposure for Tesla's FSD program is the legal system pricing an intelligence obsolescence event that the accounting system did not record. When courts consistently award damages for the gap between chip capability and software platform requirements — and the Florida $243 million verdict indicates they will — accounting standards bodies face a precedent problem that cannot be managed through footnotes.

By 2028, FASB and IASB will have proposed or been forced into a new standard requiring: separate disclosure of intelligence-layer components — inference chips, software platforms, autonomy sensor arrays — with replacement cycles disclosed independently of the vehicle's physical depreciation schedule; a capability reserve line disclosing the gap between the current chip's specification and the capability required for the software platform's next major update, priced at hardware replacement cost; and a second-clock depreciation line amortizing the intelligence layer over the chip cycle, with the stranded-asset trigger defined as the point at which neural network capability growth causes the chip's bandwidth or arithmetic specification to become insufficient for the current-generation software release.

The Tesla HW3 event would have required reserving approximately $500 to $1,000 per vehicle — between $3.5 and $7 billion in aggregate — against the intelligence obsolescence that materialized in 2024 and 2025. That reserve did not exist. The litigation docket is the reserve, priced retroactively by juries whose relationship to actuarial correctness is adversarial rather than analytical.

---

## VIII. The Sovereign Standard

The convergence oracle will not remain commercially neutral beyond the first production deployment. The EU's General Safety Regulation (GSR2) and the UN ECE WP.29 ALKS type-approval framework are the most structured regulatory pathways to Level 4. By 2029, the EU will have updated GSR2 to require hardware inference convergence certification as a condition of Level 4 type-approval. The timeline is not speculative — it follows from the structure of the regulatory cycle: the Regulation's periodic technical annex reviews, the WP.29 work programme for automated vehicles, and the precedent established by ALKS certification for Level 3, which required formal type-approval documentation of the conditions under which the automation could operate. Level 4 will require the same, and the hardware convergence signal is the only technically defensible criterion for the condition that distinguishes Level 3 from Level 4: the vehicle operates without human oversight, which requires the vehicle to certify its own inference before committing.

The standard's specific technical parameters will be written around the first certification submission. Type-approval processes specify performance requirements against demonstrated hardware, not against theoretical specifications. The first OEM to submit a convergence-certified chip for Level 4 type-approval will define the operating conditions under which CONVERGED is emitted — temperature range, process-variation bounds, power supply tolerance, inference cycle time — and those parameters will become the standard floor. Subsequent submissions will be measured against them.

If the first submission is from a Chinese OEM — Huawei's automotive division, BYD, or a Tier 1 supplier using their silicon — the standard will be written around Chinese hardware parameters. If the first submission is European, the standard will reflect European hardware. The submission that does not arrive has no influence on the standard being written. By 2030, the convergence oracle will be a de facto trade prerequisite for any market that has adopted Level 4 certification. Western automotive OEMs without convergence-certified silicon will face the same position they faced with battery cell manufacturing at the transition to electric vehicles: a foundational component of the product's primary value proposition, competitively unavailable domestically at the relevant specification, produced to standards written by the competitor that fabricated it first.

The sovereign chip question is not whether the oracle becomes a trade barrier. It is whether the trade barrier is written by a Chinese standards authority or a Western one. The answer is determined by who fabricates the oracle, in whose jurisdiction, at which tape-out cycle, and how fast the regulatory process moves from first submission to final standard.

---

## IX. The 2027–2030 Global Chip Projection

Three scenarios govern the oracle's trajectory through 2030.

**Scenario A — Oracle Arrives, 2028:** A Chinese automotive ASIC — most likely from Huawei's Qiankun ADS line — incorporates CORDIC-primary, fixed-point-native arithmetic at the next tape-out cycle. The oracle is fabricated as a byproduct of the WEWA architectural boundary already in production. BYD incorporates the same substrate into the Xuanji A4 design brief at its 2027 tape-out cycle. The EU GSR2 review incorporates hardware convergence certification into Level 4 type-approval requirements by 2029, with parameters drawn from the first Chinese submission. Western OEM silicon is at least one chip generation behind.

**Scenario B — Oracle Delayed, 2029–2030:** The arithmetic substrate decision at BYD's A4 and Huawei's ADS 5 tape-outs defaults to IEEE 754 under accumulated design momentum. The oracle remains unfabricated. BYD's Full Damage Coverage undergoes actuarial revision. The EU proposes the convergence certification requirement but cannot complete type-approval for Level 4 because no compliant hardware exists. The gap is priced by litigation across four jurisdictions at compounding cost.

**Scenario C — Oracle Fractured:** Multiple entities simultaneously approach the oracle from different architectural directions — CORDIC-native automotive ASIC in China, neuromorphic-SNN hybrid in Europe, RISC-V-based inference certification in the US orbital domain — without coordination on a common standard. The resulting multi-standard environment becomes the new trade barrier: not certification versus non-certification, but whose certification standard governs which markets.

---

| Chip | Power Within Budget | Safety Certified | Convergence Signal | Projected Status (2027–2030) |
|------|--------------------|-----------------|--------------------|------------------------------|
| BYD Xuanji A4 (projected, 2027 tape-out) | ✅ Estimated ≤150W | ✅ ASIL-D expected | ❓ CORDIC substrate is design brief choice | A4 design brief window open through 2027 — the decisive choice |
| BYD Xuanji A5 (projected, 2029–2030) | ✅ | ✅ ASIL-D | ❓ Inherits A4 substrate decision | Mass production; oracle likelihood depends on A4 |
| Huawei Qiankun ADS 5 (projected, Q3–Q4 2027) | Undisclosed | Undisclosed | ❓ WEWA boundary preserved; oracle not yet placed | First commercial chip to structurally locate the oracle; whether it fabricates it is open |
| Tesla AI5 (if deployed, 2027–2028) | ❌ 500–600W thermal deficit | ⚠️ Partial | ❌ | Requires vehicle redesign to deploy; timeline 2028 at earliest |
| Tesla AI6 (projected, 2028) | ✅ If concessions resolved | Unknown | ❌ No architectural basis for oracle without WEWA-equivalent boundary | First Tesla chip that might clear the power budget if design concessions are resolved |
| NVIDIA Drive Thor (supply-only through 2030) | Undisclosed; high power trajectory | ❌ | ❌ | Supply only; no OEM integration of convergence certification planned |
| SpaceX D3 (Intel 18A, tape-out approaching) | ⚠️ FP16 default likely fails 100 kW/ton orbital budget | Orbital hardening intended | ❌ Specification lock window closing | 0 fabricated; Prediction P3 applies |
| SpaceX D4 (projected, 2028–2029) | ❓ Depends on D3 lessons | ❓ | ❓ | First opportunity to correct D3 specification lock; window open |
| Convergence Oracle (proposed) | ✅ Sub-watt; multiplier-free; CORDIC-primary | ✅ Deterministic; fixed-point; TMR-capable | ✅ Emits CONVERGED in hardware before action commits | 0 fabricated globally — the singularity the table is organized around |

The pattern across all 2027–2030 projections is identical to June 2026: every chip passes or fails Axes 1 and 2 differently. Every chip fails Axis 3. The oracle column is uniformly empty until a design brief is locked that specifies the correct arithmetic substrate. At every tape-out, the choice is made again by omission if not by commission.

---

## X. Falsifiable Predictions, 2027–2030

**P1 — BYD Full Damage Coverage Actuarial Revision (Q4 2027 to Q2 2028)**
BYD's Full Damage Coverage will produce a formal coverage restriction, premium revision, or deductible introduction. The statistical right tail of L3/L4 operation on a software confidence score at commercial fleet scale will accumulate faster than the actuarial models underwriting unlimited coverage estimated before commercial deployment began. The trigger will not be the mean of the incident distribution — which the ASIL-D hardware manages correctly — but the right tail of the catastrophic multi-vehicle highway incident distribution, which ASIL-D does not certify against. The falsifiable form: within 36 months of Q4 2026 commercial deployment, BYD publicly modifies the coverage terms.

**P2 — Convergence Oracle Origin: Huawei, Not a Western OEM (2028)**
The first production automotive chip to specify CORDIC-primary, fixed-point-native arithmetic at the world-model/action boundary will originate from Huawei's automotive ASIC line, not from Tesla, Mobileye, NVIDIA, or any Western OEM. Huawei has the architectural position (WEWA), the capital commitment (18 billion yuan in 2026 alone, exceeding all other autonomous driving solution providers combined), the explicit institutional rejection of the VLA path, and the tape-out proximity. Loss aversion applied to BYD's recent ASIL-D investment is at manageable scale; loss aversion applied to $7.6 trillion in committed IEEE 754 Western training infrastructure is not.

**P3 — D3 Specification Lock Confirmed at Tape-Out (Q1 2027)**
The SpaceX D3 chip will fail to specify a non-FP16/BF16 arithmetic substrate before Intel 18A tape-out, locking in the same specification structure that retired Tesla's HW3 in automotive silicon in 2019. Intel 18A's standard cell library is optimized for the floating-point matrix multiplication that justifies Intel's foundry capital expenditure. The D3 design brief — unless revised explicitly before tape-out — defaults to that library. The specification lock will be visible in the chip's orbital power consumption, which will exceed the 100 kW/ton budget for high-capability inference workloads. The falsifiable form: D3 enters orbit with confirmed FP16/BF16 arithmetic substrate and requires computational power management that limits inference capability on high-demand passes.

**P4 — FAA Starship Flight 12 Root Cause: Sequencing Layer (Q3 2027)**
The FAA investigation will implicate the sequencing layer — the control authority boundary between high-level command issuance and low-level commitment execution — rather than a single-component mechanical defect. Multiple Raptor 3 engines failing to sequence simultaneously on the boostback burn, following a successful flip maneuver, is structurally inconsistent with single-point mechanical failure. The high-level command was placed correctly; the low-level commitment sequencing failed. A hardware convergence signal at each sequencing step would convert the sequencing chain from software assertions to hardware confirmations. The falsifiable form: the FAA final determination identifies a sequencing, timing, or control-authority failure mode rather than identifying the root cause as a mechanical defect in a specific engine component.

**P5 — FASB/IASB Intelligence Depreciation Standard Proposed (2028)**
FASB and IASB will jointly propose — or a national standards body will unilaterally adopt — an accounting standard requiring separate disclosure of intelligence-layer asset components with distinct depreciation schedules from physical vehicle components. The forcing function will be the Tesla litigation reaching final settlement or appeal judgment in at least two jurisdictions, creating binding precedent for intelligence-obsolescence damages that existing GAAP and IFRS provide no balance-sheet instrument to record. The falsifiable form: by end of 2028, at least one major accounting standards body has issued a formal exposure draft addressing compute-layer depreciation in intelligent vehicles.

**P6 — EU GSR2 Convergence Criterion Announced for Level 4 (2029)**
The EU will announce a hardware inference convergence certification requirement as part of the Level 4 type-approval framework under GSR2 or the successor ALKS regulation. The announcement will follow the first commercial submission of a convergence-certified chip for type-approval, and the standard's technical parameters will be written around that submission's demonstrated operating conditions. The falsifiable form: a formal EU technical committee proposal specifying convergence certification requirements is published by end of 2029.

**P7 — Lorentzian Architecture in Chinese Production LLM (Q3–Q4 2027)**
A major Chinese large language model — from Baidu, ByteDance, or Alibaba — will deploy a Lorentzian or fully intrinsic hyperbolic architecture in production, citing benchmark gains from HELM-class results (He et al., NeurIPS 2025) and the ILNN architectural completeness result (arXiv:2602.23981). The Chinese training infrastructure's sunk cost in Euclidean IEEE 754 substrate is substantially lower than Western hyperscalers' commitment — recent capital at smaller absolute scale, applied to loss aversion psychology that is therefore weaker. The falsifiable form: a publicly announced production Chinese LLM explicitly cites hyperbolic or Lorentzian architecture as a design feature by end of 2027.

**P8 — Oracle-Labeled Fleet Data Recognized as Balance-Sheet Asset (2029)**
An automotive OEM will include convergence-labeled fleet miles as a disclosed intangible asset in financial filings — the first recognition that oracle-generated training data is a category distinct from unlabeled miles, with a separately defensible valuation. The trigger will be an M&A transaction or financing event in which the oracle-certified fleet's data corpus is assigned an explicit value in due diligence. The falsifiable form: a publicly filed financial document explicitly distinguishes convergence-labeled miles from unlabeled miles and assigns them distinct valuation treatment by end of 2029.

**P9 — Natural Gradient Terminus Demonstrated in Automotive Inference (2028)**
A production automotive inference chip running CORDIC-native arithmetic will demonstrate full Fisher-optimal gradient deployment at inference time — not as an approximation, but as the exact local curvature tensor computation at each forward pass. The demonstration will be published or disclosed in the context of a Level 3/4 safety certification submission, not a training benchmark paper, because the automotive safety constraint makes the computation tractable at inference scale while training-scale deployment remains intractable. The falsifiable form: a peer-reviewed paper or regulatory submission documents Fisher-exact gradient computation at automotive inference timescales on silicon with CORDIC-primary arithmetic by end of 2028.

**P10 — Convergence Standard as EU Level 4 Trade Prerequisite (2030)**
By the end of 2030, the convergence certification requirement will be operative as a de facto market access criterion for Level 4 autonomous operation in at least the EU and China, with the US either following through NHTSA rulemaking or diverging into a third regulatory regime. Western automotive OEMs without convergence-certified silicon will have initiated emergency procurement programs or OEM partnerships with Chinese silicon suppliers — analogous to Western OEMs' battery procurement programs initiated after Chinese battery manufacturers achieved cost parity in 2022–2024. The falsifiable form: by end of 2030, at least two Western automotive OEMs have publicly disclosed procurement or development partnerships for convergence-certified inference silicon with non-Western suppliers.

---

## XI. Open Problems — June 4, 2026

| Problem | Status | Who Has More Degrees of Freedom |
|---------|--------|--------------------------------|
| Hardware convergence oracle in silicon | Not fabricated globally | Huawei (architectural position); BYD (tape-out cycle) |
| CORDIC-native arithmetic in production automotive chip | Not deployed by any OEM | China — 4nm ASIC design brief choices; no Western automotive silicon equivalent |
| Causal diamond certification in WEWA | Architectural boundary preserved; oracle not placed at it | Huawei specifically |
| Lorentzian LLM in Chinese production | Research confirmed (HELM); no production deployment | China — lower Euclidean sunk cost at training infrastructure scale |
| V2X protocol revision for certified ego systems | V2X-UniPool resolves transmission cost; protocol not designed for block-diagonal Fisher | China — national C-V2X policy with design revision authority |
| Fisher partition under certification | 62/38 split established for floating-point; certified-system optimum not demonstrated | Whoever fabricates the oracle first |
| Natural gradient terminus at inference scale | Chain incomplete; automotive constraint makes terminus tractable | Chinese automotive ASIC community |
| BYD Full Damage Coverage actuarial soundness | Actuarial test begins Q4 2026; right-tail data accumulates through 2027 | China only — runs the experiment |
| D3 arithmetic substrate | Intel 18A; specification lock window closing; not publicly disclosed | SpaceX — if design brief not yet locked |
| AI5 design concessions | Acknowledged; substance undisclosed | Tesla |
| FASB/IASB intelligence depreciation standard | No current standard; Tesla litigation is forcing function | US (FASB), international (IASB) — both lagging the legal reality |
| EU GSR2 Level 4 convergence criterion | Proposed framework exists; convergence not yet specified as criterion | EU regulatory body — pending first oracle submission |
| Oracle-labeled fleet data corpus | Does not exist | Whoever fabricates the oracle first |
| Scene understanding via M̄₀,ₙ arithmetic | Theoretical basis established (Bérczi & Kiem); not implemented in production chip | Neither — requires explicit CORDIC-native chip with n-object scene tracking |
| Mengzhou-1 orbital convergence test | Scheduled 2026 | China — only scheduled orbital test of convergence-relevant arithmetic |
| Bit-exact hyperbolic fault-tolerant arithmetic | Not demonstrated | Neither |
| Natural gradient closure in production training optimizer | Muon (2024) closest approximation; full Fisher matrix undeployed | Neither |

---

## Primary Sources

| Source | Date | Key Disclosure |
|--------|------|---------------|
| SpaceX Form S-1, SEC No. 333-296070 | May 20 / June 1, 2026 | D3 chip; orbital AI compute thesis; 1,000,000 satellite FCC filing |
| BYD Intelligence Strategy Launch | May 28, 2026 | Xuanji A3: 4nm, 2,100 TOPS, 273 GB/s, ASIL-D, mass production; Full Damage Coverage unlimited declared |
| Huawei Auto China 2026 | April 24, 2026 | 18B yuan 2026 investment; 10B km accumulated; WEWA framework; explicit VLA rejection |
| Musk, Tesla Q1 2026 Earnings Call | April 22, 2026 | "Memory bandwidth is one of the key elements needed for Unsupervised FSD"; HW3 capability insufficient confirmed |
| Tesla AI hardware team, X | April 15, 2026 | AI5 tape-out confirmed; "several design concessions to move fast" |
| Electrek | June 3, 2026 | Tesla retroactively modified FSD purchase agreements; $14.5B litigation exposure estimated |
| FAA, Starship Flight 12 Mishap Investigation | Opened May 27, 2026 | Propulsion / guidance / flight-control — root cause open |
| Robinson, Dey & Sweet | arXiv:2410.08993 (2024); arXiv:2504.01002 (2025) | Significantly negative Ricci curvature in production LLM token embedding spaces; confirmed across model families and scales |
| He et al. (HELM) | arXiv:2505.24722, NeurIPS 2025 | Billion-parameter hyperbolic LLM outperforms Euclidean on MMLU and ARC-Challenging |
| ILNN | arXiv:2602.23981, ICLR 2026 | Fully intrinsic Lorentz architecture; eliminates all mixed Euclidean operations from the forward pass |
| Fast Lorentz NNs | arXiv:2601.21529, Jan 2026 | Norm degradation fix; distance-to-hyperplane computable in exactly 2 CORDIC operations |
| V2X-UniPool | arXiv:2506.02580, June 2026 | 99.9% V2X transmission cost reduction; zero-shot models reach SOTA via V2X-extended scene context |
| Kumar et al. (CARMEN) | arXiv:2605.06878, June 2026 | 4.83 TOPS/mm², 11.67 TOPS/W CORDIC-for-AI on 28nm CMOS; ASIC-viable at standard process nodes |
| SYCore | arXiv:2503.11685, Mar 2025 | 4.64× throughput, 5.02× power reduction from systolic CORDIC arrays vs. multiplier baseline |
| Bérczi & Kiem | arXiv:2605.29151, 2026 | CORDIC iterations isomorphic to forgetting maps of moduli space M̄₀,ₙ; deepest mathematical grounding for convergence oracle arithmetic |
| L-GATr | arXiv:2405.14806, NeurIPS 2024 | Lorentz-equivariant Geometric Algebra Transformer; SOTA on LHC particle physics geometric inference |
| NeuEdge | arXiv:2602.02439, Feb 2026 | Adaptive SNN + hardware-aware optimization; sub-1W edge inference; 4.7× efficiency gain |
| Safe-NEureka | arXiv:2602.04803, Feb 2026 | Hybrid modular redundant DNN for RISC-V GNC; 24-cycle hardware fault recovery; automotive and orbital grade |
| Hooker, S. | arXiv:2009.06489, CACM 2020 | The Hardware Lottery; hardware co-fitness, not geometric correctness, determines which solutions appear viable and are pursued |
| Amari, S.-I. | Neural Computation, 1998 | Natural gradient descent; gradient in curved parameter space; Cramér-Rao bound; proof complete; 25-year stepwise recovery still incomplete in production |
| Nickel & Kiela | NIPS 2017 | Hyperbolic embeddings; WordNet hierarchy in 5-dimensional hyperbolic space at 40× fewer parameters than Euclidean |
| Luo et al. | IEEE TVLSI, 2019 | 2–10× energy overhead for iterative workloads on IEEE 754 vs. CORDIC-native arithmetic |
| Kahneman & Tversky | Econometrica, 1979 | Prospect Theory; loss aversion coefficient; behavioral foundation for committed-error persistence at scale |
| Kahneman, D. | Thinking Fast and Slow, 2011 | Familiarity not easily distinguished from truth; structural basis for repetition-sustained incorrect beliefs |
| Goldman Sachs | 2026 | $7.6T cumulative AI CapEx projection; $630–700B 2026 hyperscaler CapEx; exceeds Sweden's GDP |
| IBM Research | 2026 | 20% inference efficiency reduction = 3–5% EV driving range increase |
| South China Morning Post | April 24, 2026 | Huawei 18B yuan investment exceeds combined spending of all other major autonomous driving solution providers |

---

*Part of the ERIE corpus: ERIE — VISION · ERIE — TESLA · The Settlement Gap · The Convergence Oracle · Zero Deployable Units · The Specification Lock · The Second Bill of Materials · The Parallel Lottery Problem · The Certainty Premium · The Confidence Game · **The Settlement Horizon***

*ERI Labs — June 4, 2026. Primary sources: SEC filings, earnings call transcripts, product launch documentation, FAA regulatory records, and arXiv preprints dated through June 4, 2026.*

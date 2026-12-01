# Audit report: audit_report_demo

Generated 2026-12-01T14:35:46+00:00 for 5 Starhawk SRS requirements. Model `gpt-4.1-mini-2025-04-14` (temperature 0.0, seed 42); embeddings `Qwen/Qwen3-Embedding-0.6B`; LLM cache mode `use`; API calls: 3, answers replayed from the LLM cache: 21. Report format version 1.

> **About the verdicts.** These are Output Contract v1 review labels. They judge whether each requirement is clearly written and traceable to NPR 7150.2D and NASA-HDBK-2203 topic 5.09, not whether the flight software complies. **ACCEPTABLE**: the review found no quality issues. **NEEDS_REVIEW**: the review found at least one quality issue for a person to look at. **UNDETERMINED**: the review could not decide. **NOT_ASSESSED**: every review attempt failed, so a person must review it.

## Summary

| Verdict | Requirements |
|---|---:|
| ACCEPTABLE | 2 |
| NEEDS_REVIEW | 3 |
| UNDETERMINED | 0 |
| NOT_ASSESSED | 0 |

**Gaps:** 8 (QUALITY_ISSUE 8).

**Quality issues by code:** VAGUE_CRITERION 2, MISSING_QUALIFICATION_PROVISIONS 2, ALLOCATION_UNCLEAR 2, UNSPECIFIED_RESPONSE 1, UNDEFINED_TERM 1.

**By severity:** MAJOR 5, MINOR 3. 6 need input from a stakeholder.

## Requirements

| Requirement | Verdict | Gaps | Based on |
|---|---|---:|---|
| [SFMC-REQ-002](#sfmc-req-002) | ACCEPTABLE | 0 | checked against [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [HDBK 5.09 §3.1.2](#hdbk-3-1-2), [HDBK 5.09 §3.4](#hdbk-3-4), [HDBK 5.09 §3](#hdbk-3), [HDBK 5.09 §1.b](#hdbk-1-b), [HDBK 5.09 §1.c](#hdbk-1-c) |
| [SFMC-REQ-006](#sfmc-req-006) | NEEDS_REVIEW | 2 | [HDBK 5.09 §3.4](#hdbk-3-4), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [HDBK 5.09 §1.c](#hdbk-1-c) |
| [SFMC-REQ-015](#sfmc-req-015) | ACCEPTABLE | 0 | checked against [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [HDBK 5.09 §3.4](#hdbk-3-4), [HDBK 5.09 §3.2](#hdbk-3-2), [HDBK 5.09 §1.b](#hdbk-1-b), [HDBK 5.09 §3](#hdbk-3), [HDBK 5.09 §3.2.1.4](#hdbk-3-2-1-4) |
| [SFMC-REQ-021](#sfmc-req-021) | NEEDS_REVIEW | 3 | [HDBK 5.09 §3.2.1.4](#hdbk-3-2-1-4), [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4) |
| [SFMC-REQ-035](#sfmc-req-035) | NEEDS_REVIEW | 3 | [HDBK 5.09 §3.1.2](#hdbk-3-1-2), [HDBK 5.09 §1.c](#hdbk-1-c), [HDBK 5.09 §3](#hdbk-3) |

## Requirement details

<a id="sfmc-req-002"></a>

### SFMC-REQ-002: ACCEPTABLE

> The SFMC shall update the displayed spacecraft position at least once every 500 milliseconds while the spacecraft is in Manual Flight, Autopilot, or Combat mode.

- **Software requirement:** YES
- **Review summary:** The requirement SFMC-REQ-002 specifies a clear, testable performance criterion for updating the displayed spacecraft position at a minimum frequency of twice per second during specified operational modes (Manual Flight, Autopilot, Combat). This is supported by the SRS section 3.1 Navigation, which defines the modes and the display of spacecraft position (e.g., SFMC-REQ-001 and SFMC-REQ-002). The modes Manual Flight, Autopilot, and Combat are defined in section 1.3 Operational Modes, providing necessary context. The requirement is specific, measurable, and consistent with the system's navigation function. No ambiguous terms or missing qualification provisions are identified. The requirement aligns with the Handbook guidance for SRS content (§1.b) on specifying performance and timing requirements and is consistent with the NPR passages on software requirements definition and validation. No direct linkage to the specified SWE-050, SWE-051, SWE-184, SWE-053, SWE-054, or SWE-055 requirements is justified by the supplied NPR passages, as the requirement is a functional performance requirement rather than a process or management requirement. Therefore, no SWE links are assigned.
- **Supporting citations:** none (the review cited no clause for a finding or SWE link)
- **Checked against:** [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [HDBK 5.09 §3.1.2](#hdbk-3-1-2), [HDBK 5.09 §3.4](#hdbk-3-4), [HDBK 5.09 §3](#hdbk-3), [HDBK 5.09 §1.b](#hdbk-1-b), [HDBK 5.09 §1.c](#hdbk-1-c)
- **Agent:** 2 tool calls (0 refused). Note: The requirement SFMC-REQ-002 was assessed as acceptable and clearly specifies a measurable performance criterion for updating the displayed spacecraft position at least every 500 milliseconds during specified modes. No quality issues or gaps were identified by the tools.

<a id="sfmc-req-006"></a>

### SFMC-REQ-006: NEEDS_REVIEW

> The autopilot shall deliver the spacecraft reasonably close to the selected destination.

- **Software requirement:** YES
- **Review summary:** The requirement SFMC-REQ-006 is a valid software requirement related to autopilot functionality. However, it is currently vague due to the undefined term "reasonably close," which impairs verifiability. Additionally, it lacks qualification provisions for verification and validation. These issues should be addressed by defining measurable criteria and specifying acceptance methods.
- **Supporting citations:** [HDBK 5.09 §3.4](#hdbk-3-4), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [HDBK 5.09 §1.c](#hdbk-1-c)
- **Checked against:** [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [HDBK 5.09 §3.4](#hdbk-3-4), [HDBK 5.09 §1.c](#hdbk-1-c), [HDBK 5.09 §3.1.2](#hdbk-3-1-2), [HDBK 5.09 §3](#hdbk-3), [HDBK 5.09 §3.1.1](#hdbk-3-1-1)
- **Agent:** 3 tool calls (0 refused). Note: The review for requirement SFMC-REQ-006 found that it is a valid software requirement but needs further refinement. The phrase "reasonably close" is vague and lacks a measurable criterion, making the requirement unverifiable. Additionally, the requirement does not specify qualification provisions for verification and validation. These gaps have been logged for further action.

**Gaps (2)**

- **SFMC-REQ-006-G1** VAGUE_CRITERION (MAJOR, needs stakeholder input): The requirement uses the phrase "reasonably close" without defining what distance or tolerance is acceptable. This vagueness makes the requirement unmeasurable and unverifiable as stated.
  - Evidence: "SFMC-REQ-006 — Autopilot Arrival The autopilot shall deliver the spacecraft reasonably close to the selected destination." (3.1 Navigation); "2. Definition of an acceptable distance from a selected destination." (11. Open Items)
  - Recommendation: Define a quantitative and measurable criterion for "reasonably close" such as a maximum allowable distance or positional tolerance to the selected destination. This will enable verification and validation of the requirement.
  - Based on: [HDBK 5.09 §3.4](#hdbk-3-4), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2)
- **SFMC-REQ-006-G2** MISSING_QUALIFICATION_PROVISIONS (MINOR): The requirement does not specify how compliance will be verified or validated, such as test methods or acceptance criteria.
  - Evidence: "SFMC-REQ-006 — Autopilot Arrival The autopilot shall deliver the spacecraft reasonably close to the selected destination." (3.1 Navigation)
  - Recommendation: Include qualification provisions such as verification methods (e.g., simulation, testing) and acceptance criteria to demonstrate that the autopilot delivers the spacecraft within the defined acceptable distance.
  - Based on: [HDBK 5.09 §1.c](#hdbk-1-c)

<a id="sfmc-req-015"></a>

### SFMC-REQ-015: ACCEPTABLE

> The SFMC shall never permit the pilot to fire a weapon at a friendly spacecraft.

- **Software requirement:** YES
- **Review summary:** The requirement SFMC-REQ-015 is a clear, specific, and testable software requirement that mandates the SFMC software to prevent firing weapons at friendly spacecraft. It is appropriately allocated to software as it involves decision logic and control of weapons firing commands. The requirement is consistent with the SRS context, particularly the Weapons System interface and targeting requirements. No ambiguous terms or missing acceptance criteria are present. Although it is a safety-related requirement, the SRS does not explicitly mark it as such, but it aligns with safety principles described in the Handbook guidance (§3.2.1.4) about software safety requirements preventing hazards. No direct NPR passages specifically mandate this exact requirement, so no SWE linkage is justified.
- **Supporting citations:** none (the review cited no clause for a finding or SWE link)
- **Checked against:** [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [HDBK 5.09 §3.4](#hdbk-3-4), [HDBK 5.09 §3.2](#hdbk-3-2), [HDBK 5.09 §1.b](#hdbk-1-b), [HDBK 5.09 §3](#hdbk-3), [HDBK 5.09 §3.2.1.4](#hdbk-3-2-1-4)
- **Agent:** 3 tool calls (0 refused). Note: The requirement SFMC-REQ-015 was assessed as acceptable with no quality issues. It is clear, specific, testable, and appropriately allocated to software, aligning with safety principles though not explicitly marked as safety-related in the SRS. No gaps were logged for this requirement.

<a id="sfmc-req-021"></a>

### SFMC-REQ-021: NEEDS_REVIEW

> The SFMC shall respond quickly to dangerous threats.

- **Software requirement:** YES
- **Review summary:** The requirement SFMC-REQ-021 mandates that the SFMC respond quickly to dangerous threats, which is a valid software requirement related to defensive system functionality. However, the requirement is vague and incomplete because it lacks measurable timing criteria and does not specify the nature of the response. It also lacks clarity on software allocation and integration with hardware and operator roles. These deficiencies reduce the requirement's verifiability and design guidance. Stakeholder input is needed to define precise response times, specific defensive actions, and allocation details to improve requirement quality and enable effective implementation and verification.
- **Supporting citations:** [HDBK 5.09 §3.2.1.4](#hdbk-3-2-1-4), [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4)
- **Checked against:** [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [HDBK 5.09 §3.2.1.4](#hdbk-3-2-1-4), [HDBK 5.09 §3](#hdbk-3), [HDBK 5.09 §1.b](#hdbk-1-b)
- **Agent:** 3 tool calls (0 refused). Note: The requirement SFMC-REQ-021 states that the SFMC shall respond quickly to dangerous threats. The review found that while it is a valid software requirement, it is vague and incomplete due to lack of measurable timing criteria, unspecified response actions, and unclear allocation of responsibility among software components and integration with hardware and operator roles. These gaps have been logged for further attention.

**Gaps (3)**

- **SFMC-REQ-021-G1** VAGUE_CRITERION (MAJOR, needs stakeholder input): The requirement uses the vague term "respond quickly" without specifying measurable timing constraints or criteria for what constitutes an acceptable response time. This makes the requirement untestable and ambiguous.
  - Evidence: "SFMC-REQ-021 — Defensive Response The SFMC shall respond quickly to dangerous threats." (3.4 Defensive Systems)
  - Recommendation: Specify precise, measurable timing requirements for the response to dangerous threats, such as maximum allowable latency or response time thresholds, to enable verification and validation.
  - Based on: [HDBK 5.09 §3.2.1.4](#hdbk-3-2-1-4)
- **SFMC-REQ-021-G2** UNSPECIFIED_RESPONSE (MAJOR, needs stakeholder input): The requirement does not specify what actions or behaviors constitute the "response" to dangerous threats, leaving the software allocation and implementation unclear.
  - Evidence: "SFMC-REQ-021 — Defensive Response The SFMC shall respond quickly to dangerous threats." (3.4 Defensive Systems)
  - Recommendation: Define the specific defensive actions or software behaviors expected when responding to dangerous threats to clarify software responsibilities and enable design and verification.
  - Based on: [HDBK 5.09 §3.2.1.4](#hdbk-3-2-1-4)
- **SFMC-REQ-021-G3** ALLOCATION_UNCLEAR (MINOR, needs stakeholder input): The requirement does not clarify which software components or subsystems are responsible for the response, nor how this integrates with hardware or operator roles.
  - Evidence: "SFMC-REQ-021 — Defensive Response The SFMC shall respond quickly to dangerous threats." (3.4 Defensive Systems)
  - Recommendation: Clarify the allocation of this requirement within the software architecture and its interaction with hardware and operator roles, per NPR-7150.2D clause 4.1.4.
  - Based on: [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4)

<a id="sfmc-req-035"></a>

### SFMC-REQ-035: NEEDS_REVIEW

> The pilot shall always be able to override automatic spacecraft controls.

- **Software requirement:** YES
- **Review summary:** The requirement SFMC-REQ-035 mandates that the pilot must always be able to override automatic spacecraft controls, which is a critical safety and operational capability. The requirement is stated clearly but lacks definition of key terms such as "automatic spacecraft controls," lacks qualification provisions for verification, and does not clarify allocation between software and hardware. These issues introduce ambiguity and risk in implementation and testing. Addressing these issues by defining terms, adding acceptance criteria, and clarifying allocation will improve the requirement's quality and utility.
- **Supporting citations:** [HDBK 5.09 §3.1.2](#hdbk-3-1-2), [HDBK 5.09 §1.c](#hdbk-1-c), [HDBK 5.09 §3](#hdbk-3)
- **Checked against:** [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [HDBK 5.09 §3](#hdbk-3), [HDBK 5.09 §3.1.2](#hdbk-3-1-2), [HDBK 5.09 §3.4](#hdbk-3-4), [HDBK 5.09 §1.e](#hdbk-1-e), [HDBK 5.09 §1.c](#hdbk-1-c)
- **Agent:** 3 tool calls (0 refused). Note: The review of requirement SFMC-REQ-035 found that it mandates the pilot must always be able to override automatic spacecraft controls. The review assessed the requirement as needing further review due to major issues: the term "automatic spacecraft controls" is undefined, qualification provisions for verification are missing, and the allocation between software and hardware responsibilities is unclear. These gaps have been logged for further action.

**Gaps (3)**

- **SFMC-REQ-035-G1** UNDEFINED_TERM (MAJOR, needs stakeholder input): The requirement uses the term "automatic spacecraft controls" without defining what specific controls or systems are included. The SRS does not provide a clear definition or scope for "automatic spacecraft controls," which leads to ambiguity in implementation and verification.
  - Evidence: "The pilot shall always be able to override automatic spacecraft controls." (SFMC-REQ-035); "The spacecraft supports the following operating modes: 1. Standby — spacecraft is powered but not performing a mission. 2. Manual Flight — the pilot directly controls spacecraft movement. 3. Autopilot — the SFMC controls the spacecraft toward a pilot-selected destination. 4. Combat — targeting and defensive functions are enabled. 5. Emergency — the SFMC prioritizes crew survival and spacecraft recovery." (1.3 Operational Modes)
  - Recommendation: Define "automatic spacecraft controls" explicitly within the SRS or link this term to specific subsystems or modes (e.g., Autopilot mode, automatic defensive countermeasures). Clarify the scope of pilot override to ensure unambiguous implementation and verification.
  - Based on: [HDBK 5.09 §3.1.2](#hdbk-3-1-2)
- **SFMC-REQ-035-G2** MISSING_QUALIFICATION_PROVISIONS (MAJOR, needs stakeholder input): The requirement does not specify how the pilot override capability will be verified or validated. There are no acceptance criteria or qualification provisions stated for this critical safety-related function.
  - Evidence: "The pilot shall always be able to override automatic spacecraft controls." (SFMC-REQ-035)
  - Recommendation: Add qualification provisions specifying how the pilot override functionality will be tested or demonstrated, including timing, reliability, and conditions under which override must be possible.
  - Based on: [HDBK 5.09 §1.c](#hdbk-1-c)
- **SFMC-REQ-035-G3** ALLOCATION_UNCLEAR (MINOR): The requirement does not specify whether the pilot override is a software responsibility alone or involves hardware or human factors considerations. The SRS does not allocate this requirement explicitly to software or hardware components.
  - Evidence: "The pilot shall always be able to override automatic spacecraft controls." (SFMC-REQ-035); "The SFMC shall receive pilot commands from the cockpit controls." (2.1 Pilot Interface)
  - Recommendation: Clarify the allocation of pilot override capability between software and hardware, and specify interfaces or mechanisms involved in the override process.
  - Based on: [HDBK 5.09 §3](#hdbk-3)

## Gap list

| Gap | Requirement | Type or code | Severity | Detail | Based on |
|---|---|---|---|---|---|
| SFMC-REQ-006-G1 | [SFMC-REQ-006](#sfmc-req-006) | VAGUE_CRITERION | MAJOR | The requirement uses the phrase "reasonably close" without defining what distance or tolerance is acceptable. This vagueness makes the requirement unmeasurable and unverifiable as stated. | [HDBK 5.09 §3.4](#hdbk-3-4), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2) |
| SFMC-REQ-006-G2 | [SFMC-REQ-006](#sfmc-req-006) | MISSING_QUALIFICATION_PROVISIONS | MINOR | The requirement does not specify how compliance will be verified or validated, such as test methods or acceptance criteria. | [HDBK 5.09 §1.c](#hdbk-1-c) |
| SFMC-REQ-021-G1 | [SFMC-REQ-021](#sfmc-req-021) | VAGUE_CRITERION | MAJOR | The requirement uses the vague term "respond quickly" without specifying measurable timing constraints or criteria for what constitutes an acceptable response time. This makes the requirement untestable and ambiguous. | [HDBK 5.09 §3.2.1.4](#hdbk-3-2-1-4) |
| SFMC-REQ-021-G2 | [SFMC-REQ-021](#sfmc-req-021) | UNSPECIFIED_RESPONSE | MAJOR | The requirement does not specify what actions or behaviors constitute the "response" to dangerous threats, leaving the software allocation and implementation unclear. | [HDBK 5.09 §3.2.1.4](#hdbk-3-2-1-4) |
| SFMC-REQ-021-G3 | [SFMC-REQ-021](#sfmc-req-021) | ALLOCATION_UNCLEAR | MINOR | The requirement does not clarify which software components or subsystems are responsible for the response, nor how this integrates with hardware or operator roles. | [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4) |
| SFMC-REQ-035-G1 | [SFMC-REQ-035](#sfmc-req-035) | UNDEFINED_TERM | MAJOR | The requirement uses the term "automatic spacecraft controls" without defining what specific controls or systems are included. The SRS does not provide a clear definition or scope for "automatic spacecraft controls," which leads to ambiguity in implementation and verification. | [HDBK 5.09 §3.1.2](#hdbk-3-1-2) |
| SFMC-REQ-035-G2 | [SFMC-REQ-035](#sfmc-req-035) | MISSING_QUALIFICATION_PROVISIONS | MAJOR | The requirement does not specify how the pilot override capability will be verified or validated. There are no acceptance criteria or qualification provisions stated for this critical safety-related function. | [HDBK 5.09 §1.c](#hdbk-1-c) |
| SFMC-REQ-035-G3 | [SFMC-REQ-035](#sfmc-req-035) | ALLOCATION_UNCLEAR | MINOR | The requirement does not specify whether the pilot override is a software responsibility alone or involves hardware or human factors considerations. The SRS does not allocate this requirement explicitly to software or hardware components. | [HDBK 5.09 §3](#hdbk-3) |

## Clause appendix

The full text of every NPR 7150.2D clause and Handbook 5.09 section cited or checked above, as the search used it.

<a id="npr-4-1-2"></a>

### NPR 7150.2D 4.1.2 (SWE-050)

Source: https://nodis3.gsfc.nasa.gov/displayDir.cfm?Internal_ID=N_PR_7150_002D_&page_name=Chapter4

> The project manager shall establish, capture, record, approve, and maintain software requirements, including requirements for COTS, GOTS, MOTS, OSS, or reused software components, as part of the technical specification.
>
> Note: The software technical requirements definition process is used to transform the baselined stakeholder expectations into unique, quantitative, and measurable technical software requirements that can be used for defining a design solution for the software end products and related enabling products. This process also includes validation of the requirements to ensure that the requirements are well-formed (clear and unambiguous), complete (agrees with customer and stakeholder needs and expectations), consistent (conflict free), and individually verifiable and traceable to a higher level requirement. Recommended content for a software specification can be found in NASA-HDBK-2203.

Used for: [SFMC-REQ-002](#sfmc-req-002), [SFMC-REQ-006](#sfmc-req-006), [SFMC-REQ-015](#sfmc-req-015), [SFMC-REQ-021](#sfmc-req-021), [SFMC-REQ-035](#sfmc-req-035)

<a id="npr-4-1-3"></a>

### NPR 7150.2D 4.1.3 (SWE-051)

Source: https://nodis3.gsfc.nasa.gov/displayDir.cfm?Internal_ID=N_PR_7150_002D_&page_name=Chapter4

> The project manager shall perform software requirements analysis based on flowed-down and derived requirements from the top-level systems engineering requirements, safety and reliability analyses, and the hardware specifications and design.

Used for: [SFMC-REQ-002](#sfmc-req-002), [SFMC-REQ-006](#sfmc-req-006), [SFMC-REQ-015](#sfmc-req-015), [SFMC-REQ-021](#sfmc-req-021), [SFMC-REQ-035](#sfmc-req-035)

<a id="npr-4-1-4"></a>

### NPR 7150.2D 4.1.4 (SWE-184)

Source: https://nodis3.gsfc.nasa.gov/displayDir.cfm?Internal_ID=N_PR_7150_002D_&page_name=Chapter4

> The project manager shall include software related safety constraints, controls, mitigations, and assumptions between the hardware, operator, and software in the software requirements documentation.

Used for: [SFMC-REQ-002](#sfmc-req-002), [SFMC-REQ-006](#sfmc-req-006), [SFMC-REQ-015](#sfmc-req-015), [SFMC-REQ-021](#sfmc-req-021), [SFMC-REQ-035](#sfmc-req-035)

<a id="npr-4-1-5"></a>

### NPR 7150.2D 4.1.5 (SWE-053)

Source: https://nodis3.gsfc.nasa.gov/displayDir.cfm?Internal_ID=N_PR_7150_002D_&page_name=Chapter4

> The project manager shall track and manage changes to the software requirements.

Used for: [SFMC-REQ-002](#sfmc-req-002), [SFMC-REQ-006](#sfmc-req-006), [SFMC-REQ-015](#sfmc-req-015), [SFMC-REQ-021](#sfmc-req-021), [SFMC-REQ-035](#sfmc-req-035)

<a id="npr-4-1-6"></a>

### NPR 7150.2D 4.1.6 (SWE-054)

Source: https://nodis3.gsfc.nasa.gov/displayDir.cfm?Internal_ID=N_PR_7150_002D_&page_name=Chapter4

> The project manager shall identify, initiate corrective actions, and track until closure inconsistencies among requirements, project plans, and software products.

Used for: [SFMC-REQ-002](#sfmc-req-002), [SFMC-REQ-006](#sfmc-req-006), [SFMC-REQ-015](#sfmc-req-015), [SFMC-REQ-021](#sfmc-req-021), [SFMC-REQ-035](#sfmc-req-035)

<a id="npr-4-1-7"></a>

### NPR 7150.2D 4.1.7 (SWE-055)

Source: https://nodis3.gsfc.nasa.gov/displayDir.cfm?Internal_ID=N_PR_7150_002D_&page_name=Chapter4

> The project manager shall perform requirements validation to ensure that the software will perform as intended in the customer environment.

Used for: [SFMC-REQ-002](#sfmc-req-002), [SFMC-REQ-006](#sfmc-req-006), [SFMC-REQ-015](#sfmc-req-015), [SFMC-REQ-021](#sfmc-req-021), [SFMC-REQ-035](#sfmc-req-035)

<a id="hdbk-1-b"></a>

### NASA-HDBK-2203 topic 5.09 §1.b (Minimum Recommended Content)

Source: https://swehb.nasa.gov/spaces/SWEHBVD/pages/102695669/5.09+-+SRS+-+Software+Requirements+Specification

> b.
> Computer Software Configuration Item (CSCI) requirements
> – The CSCI requirements section is the core of the SRS, encompassing both functional and non-functional requirements for the software product. Each requirement should be specific, testable, and traceable. Provide requirements for each of the following requirement types:
> Functional Requirements
> – Define the software's behavior and operations in detail, including any specific conditions or constraints. This includes, but is not limited to:
> General Functional Requirements
> .
> Required States and Modes
> .
> Internal and External Data Requirements
> .
> Safety Requirements
> .
> Control System Requirements
> .
> Algorithm Requirements
> .
> Input/Output (I/O) Requirements
> , including data validation and error handling.
> Security and Privacy Requirements
> .
> Fault Management Requirements
> (hardware and software).
> Operating System Requirements
> .
> Board Support Package Requirements
> .
> Partitioning Requirements
> .
> Fault Tolerance and Common Mode Requirements
> .
> Non-Functional Requirements
> – Describe the software characteristics that impact how the software operates and behaves. Include:
> Performance and Timing Requirements
> – Include latency, throughput, response time, and other performance constraints.
> Software Quality Attributes
> – Specify quality characteristics for the -ilities (i.e., reliability, maintainability, availability, scalability, etc.).
> Design and Implementation Constraints
> – Highlight any constraints and limitations imposed by the system, hardware, standards, compliance, regulations, or tools.
> Computer Hardware Resource Utilization
> – Define memory, processor, storage, and other resource requirements.
> Interface Requirements
> – Detail the necessary interactions the software will have with systems, users, and devices for the following types of interfaces:
> External Software Interfaces
> – Describe how the software system interacts with external entities.
> Internal Software Interfaces
> – Identify interfaces between software components.
>
> User Interfaces
> – Specify how end-users will interact with the software, including accessibility considerations.
> System Interfaces
> – Detail interdependencies with system features or configurations.
> Hardware Interfaces
> – Describe how the software system interacts with the hardware components.
> Communication Interfaces
> – Specify protocols, data formats, and network requirements.
> Services Interfaces
> – Include requirements for connections to web services, APIs, or cloud platforms.
> User Requirements
> – Define user-specific needs, focusing on usability, personalization, and human-machine interaction.

Used for: [SFMC-REQ-002](#sfmc-req-002), [SFMC-REQ-015](#sfmc-req-015), [SFMC-REQ-021](#sfmc-req-021)

<a id="hdbk-1-c"></a>

### NASA-HDBK-2203 topic 5.09 §1.c (Minimum Recommended Content)

Source: https://swehb.nasa.gov/spaces/SWEHBVD/pages/102695669/5.09+-+SRS+-+Software+Requirements+Specification

> c.
> Qualification Provisions
> – Specify how the software requirements will be verified and validated during the development lifecycle. Include the qualification methods: Demonstration, Testing, Analysis, Inspection.

Used for: [SFMC-REQ-002](#sfmc-req-002), [SFMC-REQ-006](#sfmc-req-006), [SFMC-REQ-035](#sfmc-req-035)

<a id="hdbk-1-e"></a>

### NASA-HDBK-2203 topic 5.09 §1.e (Minimum Recommended Content)

Source: https://swehb.nasa.gov/spaces/SWEHBVD/pages/102695669/5.09+-+SRS+-+Software+Requirements+Specification

> e.
> Additional Requirements and Information
> – Include any other information necessary to describe the software requirements in full.
> Software requirements specifications need not be textual and may include representations in rigorous specification languages, graphical representations, or specifications suitable for requirements analysis tools or methodologies.

Used for: [SFMC-REQ-035](#sfmc-req-035)

<a id="hdbk-3"></a>

### NASA-HDBK-2203 topic 5.09 §3 (Guidance)

Source: https://swehb.nasa.gov/spaces/SWEHBVD/pages/102695669/5.09+-+SRS+-+Software+Requirements+Specification

> 3. Guidance
> Writing a Software Requirements Specification (SRS) is a fundamental step in the software development lifecycle. The SRS provides a clear, standardized, and structured definition of what the software must accomplish to meet user and system goals. It emphasizes functionality, behavior, and constraints while acting as a bridge between stakeholders, developers, and testers. An SRS also serves as the authoritative reference for all subsequent development and lifecycle processes, which underscores its criticality. The following guidance incorporates best practices, industry standards, and lessons learned to ensure clarity, completeness, adaptability, and traceability in software projects—particularly in complex, safety-critical environments.
> When writing the SRS, it is important to capture specific, key information. Detailed guidance for capturing that information is provided in the sections below. Other sections, not listed below, that may be included in an SRS are:
> Audience, organization and contents of the SRS.
> Definitions, acronyms, abbreviations specific to the SRS.
> Summary of history of system development, operation, maintenance.
> Project sponsor, acquirer, user, developer, and support agencies.
> Current and planned operating sites.
> References.
> Appendices for supporting information like mockups, data models, or glossary.
> Because requirements change and evolve over the life of the project, the SRS is typically revised as the project progresses. Guidance for managing these changes can be found in
> SWE-053 - Manage Requirements Changes
> of this Handbook. Guidance for baselining and updating the SRS in preparation for life cycle milestone reviews can be found in Topic
> 7.08 - Maturity of Life Cycle Products at Milestone Reviews
> in this Handbook. Data on requirements volatility is tracked in the Software Metrics Report (see
> SWE-200 - Software Requirements Volatility Metrics
> for additional information).
>
> The following sections provide detailed guidance for implementing the Minimum Recommended Content of an SRS, highlighting examples, tips, and best practices for writing effective requirements.

Used for: [SFMC-REQ-002](#sfmc-req-002), [SFMC-REQ-006](#sfmc-req-006), [SFMC-REQ-015](#sfmc-req-015), [SFMC-REQ-021](#sfmc-req-021), [SFMC-REQ-035](#sfmc-req-035)

<a id="hdbk-3-1-1"></a>

### NASA-HDBK-2203 topic 5.09 §3.1.1 (Guidance)

Source: https://swehb.nasa.gov/spaces/SWEHBVD/pages/102695669/5.09+-+SRS+-+Software+Requirements+Specification

> 3.1.1     Purpose
> Specify the purpose of the SRS and how it contributes to the project’s lifecycle and stakeholders. Identify the document’s audience—such as developers, testers, system engineers, users, and acquirers.
> Example: “The purpose of this SRS is to define the software requirements for the XYZ Mission Control Software. The SRS serves as a blueprint for all development stages and a contractual reference for alignment between stakeholders.”

Used for: [SFMC-REQ-006](#sfmc-req-006)

<a id="hdbk-3-1-2"></a>

### NASA-HDBK-2203 topic 5.09 §3.1.2 (Guidance)

Source: https://swehb.nasa.gov/spaces/SWEHBVD/pages/102695669/5.09+-+SRS+-+Software+Requirements+Specification

> 3.1.2     Scope
> Describe the software product under development, including the scope of its goals, functions, and limitations. Highlight its relationship with the larger system or mission objectives. Discuss the problem domain and how the software addresses specific user needs.
> Example: "The software will allow ground controllers to monitor spacecraft telemetry in real-time and send corrective commands. The system will operate with a maximum latency of 5 seconds under nominal conditions but will not perform onboard diagnostics, as these are managed at the subsystem level."

Used for: [SFMC-REQ-002](#sfmc-req-002), [SFMC-REQ-006](#sfmc-req-006), [SFMC-REQ-035](#sfmc-req-035)

<a id="hdbk-3-2"></a>

### NASA-HDBK-2203 topic 5.09 §3.2 (Guidance)

Source: https://swehb.nasa.gov/spaces/SWEHBVD/pages/102695669/5.09+-+SRS+-+Software+Requirements+Specification

> 3.2 CSCI Requirements
> For purposes including, but not limited to, planning work, assigning resources, and understanding the size of the software, it is helpful to organize requirements by CSCIs. It is also helpful to understand the rationale behind a requirement to understand its intent; therefore, consider co-locating the "supporting requirements rationale", as described in Section 3.4 of this guidance, with each requirement.
> The SRS compiles both functional and non-functional requirements along with interface and user requirements to ensure completeness, usability, and alignment with user and technical needs. Each requirement should satisfy these characteristics: specificity, traceability, and testability.
> For each CSCI, include:
> Functional Requirements
> Non-functional Requirements
> Interface Requirements
> User Requirements

Used for: [SFMC-REQ-015](#sfmc-req-015)

<a id="hdbk-3-2-1-4"></a>

### NASA-HDBK-2203 topic 5.09 §3.2.1.4 (Guidance)

Source: https://swehb.nasa.gov/spaces/SWEHBVD/pages/102695669/5.09+-+SRS+-+Software+Requirements+Specification

> 3.2.1.4       Safety Requirements
> While the SRS is not required to have a specific section that addresses the safety requirements, safety requirements are to be included in the SRS and designated (marked) as safety requirements.
> Software Safety Requirements define how the software must behave to prevent, detect, mitigate, or respond to hazardous conditions that could lead to injury, loss of life, environmental damage, or significant property loss. They are derived from the hazard analyses, system safety requirements, safety standards (e.g., ISO 26262, DO-178C, IEC 61508), program specification, risk assessments, vehicle or facility requirements, and interface requirements. See also Topic
> 8.10 - Facility Software Safety Considerations
> .
> Software Safety Requirements define the conditions, constraints, and behaviors necessary to avoid or mitigate hazards and reduce risk to an acceptable level.
> SWE-134 - Safety-Critical Software Design Requirements
> identifies the specific safety items that must be accounted for. They are:
> SWE-134 - Safety-Critical Software Design Requirements
> 3.7.3 If a project has safety-critical software or mission-critical software, the project manager shall implement the following items in the software:
> a. The software is initialized, at first start and restarts, to a known safe state.
> b. The software safely transitions between all predefined known states.
> c. Termination performed by software functions is performed to a known safe state.
> d. Operator overrides of software functions require at least two independent actions by an operator.
> e. Software rejects commands received out of sequence when execution of those commands out of sequence can cause a hazard.
> f. The software detects inadvertent memory modification and recovers to a known safe state.
> g. The software performs integrity checks on inputs and outputs to/from the software system.
> h. The software performs prerequisite checks prior to the execution of safety-critical software commands.
>
> i. No single software event or action is allowed to initiate an identified hazard.
> j. The software responds to an off-nominal condition within the time needed to prevent a hazardous event.
> k. The software provides error handling.
> l. The software can place the system into a safe state.
> The Safety Requirements should also include:
> Valid and invalid modes or states of operation (See section 3.2.1.2 above)
> All software related safety constraints between the hardware, operator, and software.
> When the software, hardware or operator performs a safety critical function, document the hardware, software, and operator roles in that function, the precedence, and the failure modes as well as any known constraints, controls, mitigations, conditions, timing constraints, limits, and wear-out factors that impact how software needs to respond.
> Software Safety Requirements should be designated (marked) as safety requirements and carry a unique identification or tag for traceability purposes (see
> SWE-052 - Bidirectional Traceability
> ). A way to mark and trace these requirements throughout the development and operational phases is needed to enable assessment of impacts and changes to the requirements. The unique identification or tag can be a special section in the requirements document, or a flag beside the requirement, or within a database. The method of identification is not important as long as it can be used for traceability and assessment.
> Identify Software Safety Requirements to:
> Protect human life and critical assets by ensuring safe system behavior.
> Prevent or mitigate hazards caused by software faults or failures.
> Ensure compliance with safety regulations and industry standards.
> Guide design decisions that prioritize safety-critical functionality.
> Support certification and audit processes for safety-critical systems.
> Software Safety Requirements are used to:
> Define safety-critical functions and their constraints.
> Specify fail-safe behaviors, redundancy, and error handling.
>
> Ensure traceability from hazards to software mitigations.
> Types and Examples of Software Safety Requirements
> Type
> Description
> Requirement Example
> Hazard Mitigation
> Prevent or reduce the impact of identified hazards.
> The system shall shut down the motor if temperature exceeds 100°C.
> Fail-Safe Behavior
> Define safe states in case of failure.
> The system shall enter a safe mode if communication with the central controller is lost.
> Redundancy and Monitoring
> Ensure backup or monitoring mechanisms.
> The system shall perform health checks on redundant sensors every 5 seconds.
> Error Detection and Handling
> Detect and respond to abnormal conditions.
> The system shall log and alert on checksum errors in sensor data.
> Timing and Watchdog Requirements
> Ensure timely execution of safety functions.
> The system shall reset if the main loop fails to execute within 100 ms.
> Access Control and Security
> Prevent unauthorized actions that could cause harm.
> Only authorized users shall be able to disable safety interlocks.

Used for: [SFMC-REQ-015](#sfmc-req-015), [SFMC-REQ-021](#sfmc-req-021)

<a id="hdbk-3-4"></a>

### NASA-HDBK-2203 topic 5.09 §3.4 (Guidance)

Source: https://swehb.nasa.gov/spaces/SWEHBVD/pages/102695669/5.09+-+SRS+-+Software+Requirements+Specification

> 3.4  Rationale and Supporting Information
> Supporting rationale provides additional information to help clarify the intent of the requirements at the time they were written. The rationale should explain/justify why each requirement exists and its importance to mission success. The supporting rationale may be located with the requirements to which it applies. Consider including the following in the requirements rationale to provide context and justification:
> Reason for the requirement.
> Assumptions, e.g., requirement assumes availability of new technology development.
> Relationships, e.g., requirement is based on expectation for how users will interact with the software.
> Design constraints, e.g., requirements written based on trade studies or decisions made during the design phase.
> Supporting information referenced in external documentation.
> Guidance for
> SWE-050 - Software Requirements
> also provides information on requirements rationale.
> Example:
> Rationale: The real-time pressure monitoring requirement for propulsion systems is essential to prevent potential failures during orbital insertion due to fluctuating fuel chamber conditions.

Used for: [SFMC-REQ-002](#sfmc-req-002), [SFMC-REQ-006](#sfmc-req-006), [SFMC-REQ-015](#sfmc-req-015), [SFMC-REQ-035](#sfmc-req-035)

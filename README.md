# Recursive Research Data Capture

### A clinical research instrument designed around the unpredictable complexity of patient histories

*The Capable Lieutenant — A professional memoir in problems solved*

**Platform:** Claris FileMaker Pro / FileMaker Go  
**Development:** Approximately three weeks of evenings and weekends  
**Status:** Historical working prototype — retrospective engineering reconstruction  
**Clinical domain:** Pediatric orthopedic research

---

## Sometimes the investigator needs to get down on the floor

Some of the children participating in this research were in wheelchairs. Interviews might take place in examination rooms, clinic waiting areas or child-life playrooms. An investigator might need to follow a child from one location to another, or simply sit down on the floor beside them.

The interview had to travel with the investigator.

It also had to accommodate a clinical history that might be extraordinarily complicated, incompletely remembered and impossible to anticipate in its entirety when designing the research instrument.

An international team of clinical investigators studying treatment outcomes in children with skeletal disorders approached me with a problem. They were having difficulty representing those histories within the research data collection environment available to them.

I volunteered to investigate.

This repository documents what I discovered, what I built, and some of the engineering decisions that emerged along the way.

---

## The customer and the problem

Consider two seemingly straightforward questions.

> How many orthopedic surgeries has your child undergone?
>
> Please describe each of them.

The second question presents a considerable information management problem.

Each surgery may have involved multiple anatomical sites, implants, complications and subsequent interventions. Each subsequent intervention may warrant additional investigation.

The number of occurrences is unknown. The depth of the resulting history is unknown. Much of the information solicited will depend upon answers that have yet to be supplied.

The investigators needed to describe a clinical history whose eventual structure could only be discovered through the interview itself.

### The existing collection environment

My introduction to REDCap occurred through the implementation the investigators were using at the time.

The instrument I examined employed predefined fields and conditional display logic to accommodate variations in patient history. Supporting repeated observations within that implementation required anticipating the maximum number of occurrences and constructing the corresponding response structures in advance.

Consider an illustrative example.

| Design consideration | Quantity |
|---|---:|
| Maximum anticipated surgical procedures | 50 |
| Observations collected per procedure | 20 |
| Potential response fields | 1,000 |
| Procedures reported by one participant | 3 |
| Applicable response fields | 60 |
| Unused capacity for that participant | 94% |

That example excludes complications, subsequent interventions and their associated observations.

Conditional visibility made the instrument more manageable for the respondent. The underlying construction and analytical burdens remained.

These observations concern the particular implementation presented to me. They should not be interpreted as an assessment of every REDCap version, configuration or subsequent development.

---

## The problem downstream

The investigators were understandably concerned with collecting their data. As their data science collaborator, I was also concerned with what they would eventually be able to do with it.

A research warehouse of this kind could support questions at several different levels of observation.

| Research question | Unit of analysis |
|---|---|
| How many patients underwent five or more procedures? | Patient |
| Which procedures were associated with subsequent complications? | Procedure |
| Which complications required further intervention? | Complication |
| How much time elapsed between interventions? | Interval |
| Do identifiable populations exhibit similar treatment histories? | Patient trajectory |

These questions may require substantially different analytical representations of the same clinical observations.

Repeated fields embedded in wide, sparsely populated records introduce transformation requirements. Analysts may need to reshape observations, reconstruct relationships, generate features and maintain synchronization among derived datasets as corrections and exclusions occur.

I wanted to preserve the relationships between observations at the point of collection, before an analyst had to reconstruct them.

The opportunity extended beyond making the questionnaire easier to build.

---

## The design proposition

**Let the investigator define the questions. Let the patient's history determine the shape of the answers.**

I began with four requirements.

1. An investigator should be able to define a repeatable clinical concept once.
2. A participant's response should be capable of initiating additional investigation.
3. Subsequent observations should retain their relationships to the particular events that generated them.
4. The resulting interview should remain navigable by someone who understands the clinical conversation without needing to understand its underlying data structure.

The resulting prototype employed a configurable hierarchy of instrument definitions, conditional dependencies and independently instantiated response records.

```mermaid
flowchart TD
    A[Project] --> B[Section]
    B --> C[Question]
    C --> D[Label]
    D --> E{Label Type}
    E -->|Target| F[Terminal observation]
    E -->|Trigger| G{Condition satisfied?}
    G -->|No| H[No additional inquiry]
    G -->|Yes| I[Follow-up response structure]
    I --> J[Subordinate Labels]
    J --> E
```

The architecture permitted an investigator to construct increasingly complex investigative pathways through repeated application of a relatively small set of familiar operations.

---

## Development constraints

This was a voluntary undertaking alongside my regular employment.

I had approximately three weeks of evenings and weekends to become familiar with the existing collection environment, understand the investigators' requirements, develop an alternative and prepare a working demonstration.

The investigators were busy senior medical professionals distributed across multiple institutions and countries. Opportunities to obtain clarification were limited.

Their time was an important development constraint.

I needed to arrive with a sufficiently complete representation of their instrument for them to evaluate its clinical utility.

| Constraint | Design response |
|---|---|
| Limited development time | Rapid application development using familiar commercial tools |
| Limited access to investigators | Independent requirements analysis and working demonstrations |
| Existing clinic equipment | Intended operation on deployed iPads |
| Intermittent connectivity | Provision for offline collection |
| Geographically distributed research team | Portable, configured application files |
| Unpredictable patient histories | Repeatable observations and conditional branching |
| Future research requirements | Reusable instrument construction environment |
| Downstream analytical requirements | Explicit relationships, identifiers and exportable observation records |

The proposed implementation employed FileMaker Go, a freely available mobile runtime. A participating investigator could receive a configured solution file containing the research instrument and load it onto an existing device.

This was a proposed distribution concept. Institutional deployment, synchronization, security and device management would have required additional engineering and authorization.

---

# Building the instrument

## An application for constructing applications

The shortest route to a demonstration would have been to construct the investigators' specific questionnaire and hard-code its dependencies.

That seemed wasteful.

The underlying problem was likely to recur, both as the research protocol evolved and as other investigators encountered similar requirements.

I built an administrative environment that allowed an instrument designer to define much of the interview's behavior without writing application code.

In effect, the administrator constructs a small, domain-specific application through a visual interface.

### The object hierarchy

| Object | Responsibility |
|---|---|
| **Project** | Defines a research instrument and its administrative context |
| **Section** | Organizes related Questions |
| **Question** | Establishes an entry point into an investigative pathway |
| **Label** | Defines a response element and its potential downstream behavior |
| **Trigger** | Initiates a conditional follow-up |
| **Target** | Terminates a branch |
| **Package** | Groups multiple subordinate observations under a common condition |
| **Array** | Organizes related observations across Rows and Columns |
| **Survey Event** | Represents an individual interview instance |
| **Record** | Represents an instantiated response or response obligation |

Capitalization is deliberate. Question and Label have specific architectural meanings within this application.

---

## The administrative interface

The administrative environment was intentionally restrained in its visual design.

Development effort was concentrated on instrument construction, logical behavior and the ability to navigate relationships among objects.

A master-detail interaction pattern was reused throughout the environment.

- Conditional formatting identifies the object currently in focus.
- Status icons communicate the state of individual objects.
- Controls appear according to selection, position and available operations.
- Reordering preserves focus and recalculates displayed ordinal positions.
- Object definitions open in additional windows, preserving the originating context.
- Closing a subordinate window returns the administrator to the preceding level.

```text
Project Administration
    └── Section Administration
            └── Question Administration
                    └── Label Administration
                            └── Subordinate definitions
```

This approach reduced development time while allowing administrators to transfer familiarity acquired at one level to progressively more complicated construction tasks.

The objective was to minimize the number of interaction conventions an investigator needed to learn.

---

## Question — the gate

A Question establishes an entry point into the interview's underlying response structure.

Its principal configuration parameters are:

| Parameter | Purpose |
|---|---|
| Control Type | Determines how information is solicited |
| Required | Establishes a response obligation |
| Repeating | Permits additional independently addressed occurrences |

The administrator can also specify sequencing, descriptive information and contextual assistance.

### Available response controls

| Control Type | Intended behavior |
|---|---|
| Text | Short or extended free-text response |
| Number | Numeric entry with an appropriate device keyboard |
| Date | Calendar selection with variable date specificity |
| Dropdown | Single selection from a compact list |
| Radio Button | Single selection from simultaneously displayed alternatives |
| Check Box | Multiple selections |
| Portal Display | Scrollable single- or multiple-selection list |
| Media | Photographic response using the device camera |
| Array | Matrix of observations organized into Rows and Columns |
| Package | Conditional activation of multiple subordinate observations |

Package is available within the reflex architecture. At the Question level, an administrator can already create additional independent Questions.

The original embedded documentation also describes automatic substitution of a scrollable Portal Display when a selection list exceeds the capacity of its conventional presentation control.

---

## Label — the fundamental branching element

Every response is associated with a Label.

Even a simple free-text Question requires a Label. A multiple-selection Question may have many.

A Label can possess a respondent-facing name and an optional Alias or Code intended for downstream analytical use.

| Respondent-facing Label | Illustrative analytical Alias |
|---|---|
| Left thigh bone | `FEMUR_L` |
| Right thigh bone | `FEMUR_R` |
| I don't remember | `UNKNOWN` |
| None of these | `NONE` |

The two audiences have different vocabularies. The participant should encounter language appropriate to their understanding. The analyst benefits from consistent identifiers.

### Target and Trigger

Every Label is assigned a structural role.

| Property | Target | Trigger |
|---|:---:|:---:|
| Represents a response element | Yes | Yes |
| Terminates its branch | Yes | No |
| Permits subordinate Labels | No | Yes |
| Requires subordinate Labels | No | Yes |
| Initiates additional investigation | No | Conditionally |

Changing a Label from Target to Trigger reveals additional configuration controls.

These include the triggering condition, comparison value where applicable, follow-up message, Control Type, required status and repeating behavior.

The administrator is constructing a conditional expression through the interface.

```text
Source:       Saved text response
Condition:    Contains
Value:        "text"
Action:       Activate follow-up observations
```

Because subordinate Labels may themselves be configured as Triggers, the instrument can develop recursively.

---

## Packages — when one answer generates several questions

A single clinical event rarely generates a single research observation.

Learning that a child underwent surgery might establish the need to document its date, anatomical location, indication, technique and outcome.

A Package allows the investigator to define a collection of subordinate observations that become active together when a specified condition is satisfied.

An illustrative instrument might develop as follows.

```text
Has the patient undergone surgery?
│
├── No [Target]
│
└── Yes [Trigger → Package]
    │
    ├── Date of procedure
    ├── Procedure classification
    ├── Anatomical location
    ├── Surgical indication
    │
    └── Complications [Trigger → Package]
        │
        ├── Classification
        ├── Date of onset
        ├── Severity
        │
        └── Additional intervention [Trigger]
            ├── Procedure
            ├── Date
            └── Outcome
```

The investigator defines the clinical relationships. The interview instantiates the observations applicable to the participant.

Repeatability permits additional occurrences without requiring the instrument designer to anticipate their final number.

---

## Arrays — defining dimensional relationships

Arrays provide a compact mechanism for collecting a common set of attributes across multiple observations.

| Anatomical location | Fracture | Surgery | Implant | None |
|---|:---:|:---:|:---:|:---:|
| Left femur | ✓ | ✓ | ✓ | |
| Right femur | ✓ | | | |
| Left tibia | | | | ✓ |

The administrator defines the Rows and Columns independently. The application reproduces the common Column controls across the Rows.

A matrix containing 20 Rows and 10 Columns can therefore be described through 30 dimensional definitions supporting 200 potential intersections.

### Constructing an Array

The interface gradually exposes additional functionality as the Array acquires its constituent elements.

1. The first dimensional definition establishes a Row.
2. Subsequent definitions may establish additional Rows or Columns.
3. Row selection mode suppresses Column controls during Row manipulation.
4. Column selection identifies the corresponding Column across every Row.
5. Context-sensitive controls permit editing and reordering.
6. An independent lock protects the configured Array from inadvertent modification.

Reordering a Column preserves its selection and updates its displayed sequence across the Array.

The scope of an operation is visible to the administrator before the operation is performed.

### Coordinate-specific reflexes

An Array originating at the Question level can initiate reflexes from individual coordinates.

Arrays introduced through subordinate Labels terminate their respective branches.

This was a deliberate architectural limitation.

An unrestricted combination of multidimensional branching, repeatability and recursion introduced considerable implementation and validation complexity. It also complicated the determination of where an interviewer should go when selecting **Next** or **Back**.

An instrument capable of representing an extraordinarily complicated clinical history would have little practical value if the investigator became lost inside it.

---

## Helping investigators build valid instruments

Giving investigators the ability to construct conditional dependencies also gives them the opportunity to construct logically defective instruments.

The administrative environment incorporated several mechanisms intended to reduce that risk.

- Incomplete configuration requirements receive visual emphasis.
- Contextual Help explains available operations and their consequences.
- Required subordinate objects are identified as construction proceeds.
- Invalid movement operations are suppressed.
- Objects can be protected against inadvertent revision.
- Retirement allows definitions to be withdrawn without ordinary deletion.
- Internal development notes are maintained separately from respondent-facing assistance.

### Designing for interrupted work

An investigator may be called away. A browser session may terminate unexpectedly. Another administrator may subsequently inherit the unfinished work.

I considered enforcing immediate completion through restrictive navigation or automatic removal of incomplete definitions.

Both approaches risked frustrating the administrator or destroying legitimate work in progress.

Instead, the design permitted incomplete definitions to persist while preventing an unresolved configuration from becoming active.

Configuration readiness propagated through the instrument hierarchy. A consistency-checking routine was designed to locate the first offending element and navigate the administrator directly to it.

If the application knows where the problem is, the customer should not have to go looking for it.

### Designing for inheritance

Application dialogs incorporated identifiable script numbers and descriptive script names.

A support request accompanied by a screenshot could therefore provide an unfamiliar analyst with a direct starting point for investigation.

I anticipated that responsibility for maintaining the application might eventually pass to somebody I would never meet.

---

# Conducting the interview

## The investigator's environment

The administrative interface was designed for constructing instruments at a workstation.

The interview environment was designed for an investigator holding an iPad while conducting a clinical conversation.

Its presentation emphasized:

- Portrait orientation.
- Large, separated touch controls.
- High-contrast visual elements.
- Persistent identification of the working context.
- Limited exposure to administrative complexity.
- Context-dependent presentation of response controls.

The broader concept accommodated both self-directed web participation and investigator-guided collection. The implementation documented here concentrated on the latter.

Every unnecessary interaction with the application represented a potential interruption in the conversation between investigator and participant.

---

## Subject, Project and Survey Event

These were represented as distinct concepts.

The investigator begins by finding or creating a Subject.

The subsequent screen presents existing Survey Events alongside available active Projects. When no prior events exist, the empty record display is replaced with an explanation and instructions for initiating an interview.

Project descriptions are available directly from the selection screen.

This small accommodation reflects the practical reality that investigators may encounter similarly named projects or successive instrument versions. They should be able to verify the purpose of an instrument before initiating an interview.

The architecture was intended to accommodate multiple research initiatives and repeated encounters without embedding a particular study permanently into the application.

---

## Managing an interview of unknown length

At initialization, a script examines the instrument definition and creates empty records for required observations.

Additional records are instantiated as responses activate reflexes or the investigator requests additional occurrences of repeatable elements.

The interview therefore acquires its final structure progressively.

This presents a problem for conventional progress indicators. An interviewer's perfectly productive answer may increase the number of outstanding questions considerably.

Rather than relying exclusively on a fixed denominator, the application communicates outstanding response obligations at the originating Question.

| Indicator | Meaning |
|---|---|
| Checkmark | No empty, active response records remain beneath the gate |
| Hourglass | Number of outstanding active response records |
| Repeat indicator | Number of instantiated repeating branches, where applicable |
| Section status | Aggregate completion state |

An investigator returning to an interrupted interview can identify unfinished areas without traversing the entire response structure.

---

## Turning a tree into a conversation

The instrument designer experiences the research protocol as a hierarchy.

The investigator conducting an interview experiences it as a sequence of conversations.

Reconciling those perspectives was one of the more consequential design challenges.

Each originating Question opens a Question Manager containing two principal contexts:

1. The originating Question and its response controls.
2. The reflex inquiries generated by the particular occurrence currently in focus.

A common FileMaker layout houses the various response components within a slide control. The application reveals the appropriate presentation environment for the observation being collected.

Reflex inquiries are presented through a subordinate management window with their own navigation behavior.

An investigator following a complicated surgical history might find themselves several layers removed from the observation that initiated the discussion.

I wanted them to be able to come back up for air.

Closing the subordinate window returns the investigator to a familiar point of reference, where they can review the originating response, examine the generated inquiries and resume their investigation.

---

## Accommodating imperfect recollection

A parent might remember that their child underwent surgery in 2009 without remembering the month or day.

That recollection has research value.

I didn't want the limitations of a calendar widget to improve the parent's memory.

The Date control therefore accommodated three degrees of specificity.

| Available information | Representation |
|---|---|
| Exact date | `03/17/2009` |
| Month and year | `03/??/2009` |
| Year only | `??/??/2009` |

The surviving record export demonstrates that date specificity was retained independently of the underlying date value.

That distinction must survive subsequent analytical transformations. Otherwise, a placeholder month or day could be mistaken for an observed clinical fact.

---

## Accommodating the answer that doesn't fit

A participant may decline to answer. They may need to consult a medical record. Their recollection may fall outside the available choices.

A required response should not compel an investigator to manufacture information simply to advance through the instrument.

The **Convert to comment** control allows a structured observation to be replaced with a textual explanation.

The application can subsequently restore the appropriate presentation environment according to the saved response type.

This design distinguishes the obligation to account for an inquiry from the ability to supply a particular kind of answer.

One surviving development build clears working Array selections when a conversion is reversed. The intended behavior was to restore the previously validated selections when an uncommitted conversion was canceled. This is among the implementation differences requiring further reconciliation across archived versions.

---

# Preserving the history of an interview

An interview might extend across several encounters. Participants might return with additional documentation, correct a previous recollection or discover information unavailable during the original discussion.

Individual responses were timestamped upon validation.

When revisited, previously validated responses were used to repopulate the appropriate controls. A **Valid From** indicator communicated when the observation had been established.

The investigator could recover both the substance and the chronology of the preceding conversation.

### What happens when an earlier answer changes?

This becomes particularly interesting when an originating response has already generated additional validated observations.

Consider the following sequence reconstructed from an archived test dataset.

| Time | Address | Activity |
|---|---|---|
| 12:02:47 | 2.1 | Affirmative response validated |
| 12:03:03 | 2.1.1 | First-generation reflex validated |
| 12:03:21 | 2.1.1.1 | Second-generation reflex validated |
| 12:04:05 | 2.1 | Originating response corrected to negative |

The resulting historical records exhibit the following effective periods.

| Observation | Valid From | Effective Until |
|---|---|---|
| Original response | 12:02:47 | 12:04:05 |
| First descendant | 12:03:03 | 12:04:05 |
| Second descendant | 12:03:21 | 12:04:05 |
| Replacement response | 12:04:05 | Open-ended |

All three superseded observations retain their original values and relationships. They share a termination timestamp and the recorded disposition `Parent Record Corrected`.

The replacement observation becomes effective at that same instant.

```mermaid
flowchart TD
    A[Original response] --> B[First reflex]
    B --> C[Second reflex]
    A --> D[Originating answer corrected]
    D --> E[Original branch superseded]
    D --> F[Replacement response effective]
    E --> G[Historical observations retained]
```

This surviving transaction provides evidence of effective-dated record versioning and cascading invalidation of dependent observations.

It does not establish the completeness of a production-grade audit trail or the handling of every possible revision scenario.

---

## Three dimensions of observation identity

The surviving data model distinguishes several properties that are easily conflated in questionnaire exports.

| Dimension | Research significance |
|---|---|
| Structural identity | Where the observation belongs in the instrument definition |
| Instance identity | Which particular occurrence and ancestry generated it |
| Temporal identity | When the observation was considered valid |

Machine-readable identifiers coexist with hierarchical addresses, replicate paths, descriptive information, response values and temporal metadata.

An illustrative repeated structure looks like this.

```text
Originating observation
│
├── Occurrence 1
│   └── Dependent observation 1.1
│
└── Occurrence 2
    └── Dependent observation 2.1
```

The relationships are represented through record identifiers independently of the displayed numbering.

That distinction is important when an analyst needs to associate a complication with a particular surgery rather than merely establish that both occurred somewhere in a patient's history.

---

## Evidence from the surviving Records table

A retrospective examination of one archived development instance identified the following:

| Characteristic | Observed |
|---|---:|
| Total records | 141 |
| Exported fields | 45 |
| Unique record identifiers | 141 |
| Projects represented | 4 |
| Distinct Question identifiers | 45 |
| Populated response fields | 42 |
| Empty response fields | 99 |
| Explicit parent-record references | 14 |
| Unresolved parent-record references | 0 |

The export contains examples of repeated reflexes, independently addressed descendants, Array responses, date specificity and historical corrections.

Array observations are represented at the Row level, with selected Column indices capable of occupying a multivalued field. This is economical for collection, although some analytical applications require subsequent normalization.

The database was intended to preserve sufficient information for analysts to derive representations appropriate to their particular research questions.

The archived export is a development artifact. Its limited size and composition do not establish performance, referential integrity under all conditions or suitability for production research.

---

# Demonstration and institutional outcome

## Fifteen minutes

I was given approximately fifteen minutes to demonstrate the application to the investigators through Microsoft Teams.

By then, I had constructed their proposed research instrument in its entirety.

The demonstration concentrated on the behaviors that had presented difficulties in their existing collection environment. I also distributed representative CSV reports generated from simulated interview records so the investigators could examine the proposed analytical output.

The investigators subsequently sought institutional support for the application.

They were unsuccessful.

The organization identified substantial considerations surrounding validation, training, risk management, research oversight, maintenance, ownership and intellectual property.

These were legitimate concerns. The prototype was never adopted as an institutional research platform.

---

## What I was trying to demonstrate

I had anticipated that outcome.

I was a volunteer with a full-time job, an off-the-shelf application development environment, a freely available mobile runtime and approximately three weeks of evenings and weekends.

I had an opportunity to explore whether a structural limitation affecting an important research initiative could be overcome with those resources.

I also had a professional interest in establishing relationships with people whose work I admired and with whom I hoped to collaborate in the future.

What interested me was the distance between the professional software developer and the clinical investigator sitting on the floor of a hospital playroom, conducting an interview with a child in a wheelchair.

Each possesses considerable expertise. Each understands constraints that may be largely invisible to the other.

I had spent enough of my professional life in both environments to believe that I had something useful to contribute to their conversation.

A working prototype seemed like a good way to introduce myself.

---

## Planting a seed

It is difficult to ask people to reconsider an established limitation when the alternative exists only as an idea.

It becomes considerably easier when they can watch their own research instrument doing something they had understood to be impractical, and then examine the data it produces.

A professional engineering team could have discarded every line of my implementation while retaining the benefit of the requirements discovery, interaction design, data modeling and clinical workflow exploration that went into it.

I wanted the investigators to leave that meeting with a slightly larger imagination about what they could reasonably ask of their technology.

Whether the demonstration influenced subsequent institutional decisions is unknown to me.

I hope it planted a seed.

---

# Retrospective engineering assessment

## Known limitations

This repository preserves a historical prototype. Considerable additional work would have been necessary before institutional deployment could responsibly have been considered.

Areas requiring further development or independent evaluation include:

- Authentication, authorization and protection of research information.
- Device provisioning, distribution and offline synchronization.
- Concurrent editing and conflict resolution.
- Instrument version management following enrollment.
- Referential integrity during structural revisions.
- Validation of recursive dependencies and navigation behavior.
- Recovery from interrupted transactions.
- Accessibility and reliance on color-coded indicators.
- Export normalization and analytical documentation.
- Performance under substantially larger workloads.
- Formal software validation, research governance and operational support.

### Observed defects in surviving artifacts

The reconstruction has also identified specific implementation issues.

- Incomplete hierarchical address calculations in one archived build.
- Inconsistent restoration of working Array selections following canceled response conversion.
- An inconsistent expiration-date sentinel in exported records.
- Unresolved calculated values in portions of the development export.
- Validation messages that would benefit from more specific remediation guidance.

These findings are retained as part of the engineering record.

## Development history

Development proceeded through successive clones of the application. Earlier versions were deliberately retained to preserve implementation decisions and permit subsequent comparison.

Surviving files consequently represent different stages of development.

Some functionality described here is supported directly by surviving interfaces, embedded Help documentation and exported records. Other features are reconstructed from my recollection of the development process and original demonstration.

The most complete surviving version has yet to be established.

## Institutional discretion

Institutional identifiers are omitted or anonymized where practical. The clinical problem, design decisions and engineering considerations are the subjects of this retrospective.

No institutional endorsement is implied.

Demonstration materials intended for public distribution should contain synthetic data. Original development exports containing identifying information are excluded from public distribution.

This project is presented for historical, educational and engineering purposes. It is not validated for clinical use or human-subject research.

---

## About this collection

*The Capable Lieutenant* is a professional memoir organized around the problems of the people I have worked with.

Across clinical laboratory science, healthcare informatics, research analytics and application development, I have been particularly interested in the distance between what people are trying to accomplish and what their available tools permit them to do.

> I mapped the terrain between the Customer and The Thing That Would Delight Them.
>
> If the terrain was accommodating, I built them a road.
>
> If it wasn't, I built them a plane.

**Kirk A. Ryan**

>
> The subject determines the shape of the investigation.

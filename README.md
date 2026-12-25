# CAN1903 | Recursive Clinical Research Data Capture

### Designing a research instrument for a clinical history whose structure cannot be known in advance

> The limitations of a measurement instrument should not silently become limitations of the reality being measured.

---

## Project overview

CAN1903 is an experimental, metadata-driven clinical research data collection application developed in Claris FileMaker.

The project originated through conversations with a clinical research team investigating treatment outcomes in patients with complex skeletal disorders, including osteogenesis imperfecta (OI).

The research team encountered difficulties representing complex, variable-length patient histories within its existing REDCap implementation.

The underlying problem was particularly interesting.

An investigator could establish in advance which clinical questions needed to be answered. The investigator could not establish how many times each question would need to be asked, what subsequent questions might become relevant, or how deeply the resulting relationships might extend.

I began exploring an alternative architecture in which the individual subject's clinical history would determine the eventual structure of the data collection instrument.

CAN1903 was the result.

**Project status:** Historical development prototype and architectural work sample.

The accompanying Database Design Report documents the application architecture, relational model, scripts, calculations, interface components and configuration mechanisms.

The application is presented for technical examination and discussion. It has not been established as a validated production research platform.

---

## 1. The clinical problem

Consider a researcher investigating long-term outcomes following surgical treatment of a congenital skeletal disorder.

A relatively simple clinical question might be:

> Has the subject undergone previous orthopedic surgery?

An affirmative response immediately creates additional information requirements.

- How many procedures?
- At what age?
- Which anatomical sites?
- What intervention was performed?
- Were implants used?
- Were complications encountered?
- What additional interventions became necessary?
- What was the eventual outcome?

The answers to these questions may themselves generate additional questions.

A single patient may have undergone numerous surgical procedures over a period of years. Individual procedures may involve multiple anatomical sites, multiple implants, several complications and subsequent corrective interventions.

Each subsequent intervention may introduce additional observations of its own.

The eventual structure of the information varies substantially between subjects.

### A hypothetical clinical history

```text
Research subject
│
├── Surgical procedure 1
│   ├── Procedure date
│   ├── Anatomical site 1
│   │   ├── Implant 1
│   │   └── Implant 2
│   │
│   ├── Anatomical site 2
│   │   └── Implant 1
│   │
│   └── Complications
│       ├── Complication 1
│       │   ├── Corrective intervention
│       │   └── Outcome
│       │
│       └── Complication 2
│           ├── Intervention 1
│           ├── Intervention 2
│           └── Follow-up observations
│
├── Surgical procedure 2
│   ├── Procedure date
│   ├── Anatomical site
│   └── No complications
│
├── Surgical procedure 3
│   ├── Revision procedure
│   ├── Implant replacement
│   └── Additional observations
│
└── Additional procedures
    └── Additional dependent observations
```

The investigator knows the categories of information required.

The patient's history determines the number, arrangement and relationships of the observations.

A research instrument intended to accommodate this population must preserve those relationships.

A patient reporting three infections following twelve surgical procedures has supplied substantially less useful information if the investigator cannot associate each infection with the appropriate procedure, anatomical site, implant and subsequent treatment.

The relationships are part of the clinical data.

---

## 2. The limitations of predetermined structure

One approach to collecting variable-length histories is to anticipate a reasonable maximum number of occurrences and construct corresponding groups of fields.

For example:

```text
Surgery_01_Date
Surgery_01_Type
Surgery_01_Complication_01
Surgery_01_Complication_02
Surgery_01_Complication_03

Surgery_02_Date
Surgery_02_Type
Surgery_02_Complication_01
Surgery_02_Complication_02
Surgery_02_Complication_03

...

Surgery_20_Date
Surgery_20_Type
Surgery_20_Complication_01
Surgery_20_Complication_02
Surgery_20_Complication_03
```

Conditional visibility can reduce the number of fields presented to the user.

Repeating instruments can accommodate additional occurrences.

However, representing independently repeating structures within other repeating structures introduces additional design, navigation and relationship-management requirements.

The complexity grows rapidly.

Consider a hypothetical instrument allowing:

- 20 surgical interventions.
- 4 anatomical sites per intervention.
- 3 implants per anatomical site.
- 5 complications per implant.
- 3 corrective interventions per complication.

A fully expanded representation would anticipate 3,600 possible corrective intervention instances before accounting for the individual observations associated with each intervention.

Most of those structures might remain unused for most subjects.

A sufficiently complex history might still exceed an arbitrary design limit.

The motivation for CAN1903 was to explore a different representation of this problem.

### Design objective

Allow the investigator to define a reusable set of questions, response behaviors and conditional relationships.

Allow the data collection process to instantiate those structures as required by the individual subject.

The research instrument should expand in response to information acquired during its own execution.

---

## 3. Core architectural principles

The design developed around several related principles.

| Principle | Design objective |
| --- | --- |
| Separation of definition and instance | Preserve a distinction between the instrument and the observations generated through its use |
| Variable cardinality | Permit an observation structure to occur as many times as the subject's history requires, within practical system limits |
| Conditional generation | Create subordinate structures when defined conditions are satisfied |
| Recursive composition | Allow subordinate structures to generate additional subordinate structures |
| Context preservation | Maintain the relationship between an observation and its specific parent instance |
| Configurable behavior | Permit instrument construction through administrative configuration |
| Temporal preservation | Retain previously recorded observations following correction |
| Dependency management | Identify downstream observations affected by changes to parent responses |
| Contextual navigation | Allow users to traverse complex response structures without losing their location |
| Clinical fidelity | Preserve meaningful distinctions present in the information supplied by the subject |

The central distinction is between what an investigator defines and what an individual subject generates.

---

## 4. Instrument definition versus execution

CAN1903 separates the administrative construction of a research instrument from its execution during a data collection event.

### Administrative environment

The instrument designer establishes:

- Projects.
- Sections.
- Questions.
- Response types.
- Response labels.
- Conditional relationships.
- Trigger values.
- Repetition behavior.
- Array structures.
- Presentation and navigation characteristics.

### Data collection environment

The investigator:

- Selects or creates a subject.
- Establishes a data collection event.
- Selects the appropriate research instrument.
- Records observations.
- Follows conditionally generated branches.
- Creates additional repetitions as necessary.
- Reviews previously recorded responses.
- Corrects information when required.

```mermaid
flowchart LR
    subgraph Definition["Instrument definition"]
        A[Project] --> B[Section]
        B --> C[Question]
        C --> D[Response definitions]
        D --> E[Trigger conditions]
        D --> F[Repetition rules]
        D --> G[Array definitions]
    end

    subgraph Execution["Instrument execution"]
        H[Subject] --> I[Event]
        I --> J[Response instance]
        J --> K[Recorded observation]
        K --> L[Dependent response instances]
        L --> M[Additional observations]
    end

    C -. Defines .-> J
    E -. Governs .-> L
    F -. Governs .-> L
    G -. Governs .-> L
```

The administrative definitions describe the possible shape of an investigation.

The resulting records describe the actual investigation of a particular subject.

This separation permits multiple subjects to participate in the same research project while generating substantially different response structures.

---

## 5. Application architecture

The supplied FileMaker Database Design Report documents the following components.

| Component | Count |
| --- | ---: |
| Base tables | 10 |
| Relationships | 28 |
| Layouts | 24 |
| Scripts | 158 |
| Custom functions | 133 |
| Value lists | 20 |
| Project records | 8 |
| Section records | 17 |
| Question records | 103 |
| Label records | 798 |
| Response records | 100 |

These counts describe the recovered development artifact. They are provided to establish the scope of the application and facilitate technical examination.

They are not measures of application quality or production readiness.

### Base tables

| Table | Fields | Principal responsibility |
| --- | ---: | --- |
| `Person` | 15 | Research subject information |
| `Event` | 12 | Individual data collection events |
| `Project` | 20 | Research project configuration |
| `Section` | 20 | Instrument organization |
| `Question` | 60 | Primary question definitions and behavior |
| `Labels` | 93 | Response definitions, subordinate structures and trigger behavior |
| `Records` | 46 | Instantiated observations and response history |
| `conditions` | 4 | Supporting conditional logic |
| `Keys` | 10 | Supporting key structures |
| `Packets` | 7 | Supporting record structures |

### Conceptual relationship model

```mermaid
erDiagram
    PERSON ||--o{ EVENT : participates
    PROJECT ||--o{ SECTION : contains
    SECTION ||--o{ QUESTION : contains
    QUESTION ||--o{ LABEL : defines
    LABEL ||--o{ LABEL : supports
    EVENT ||--o{ RECORD : contains
    QUESTION ||--o{ RECORD : instantiates
    LABEL ||--o{ RECORD : instantiates
    RECORD ||--o{ RECORD : generates
```

This diagram presents the conceptual organization of the application.

The physical FileMaker relationship graph contains additional table occurrences supporting specific administrative, navigation, selection and response-processing contexts.

The Database Design Report remains the authoritative source for the recovered physical implementation.

---

## 6. When an answer becomes a question

One of the more consequential design decisions involved the role of response labels.

In a conventional questionnaire, a label may simply represent the human-readable description of an available answer.

For example:

```text
Has the subject experienced postoperative complications?

    [ ] Yes
    [ ] No
```

In CAN1903, a response element can carry additional configuration governing what happens when it is selected.

An answer may:

- Record an observation.
- Activate a subordinate question.
- Generate a group of questions.
- Present an array of related observations.
- Allow additional repetitions.
- Establish conditions for further branching.

A subordinate response may possess equivalent capabilities.

This explains a somewhat unusual characteristic of the database design.

The `Question` table contains 60 fields.

The `Labels` table contains 93.

The response definition has responsibilities extending considerably beyond presentation.

### Example

```mermaid
flowchart TD
    A[Previous surgery?] --> B[No]
    A --> C[Yes]

    C --> D[Describe procedure]
    D --> E[Complications?]

    E --> F[No]
    E --> G[Yes]

    G --> H[Identify complication]
    H --> I[Intervention required?]

    I --> J[No]
    I --> K[Yes]

    K --> L[Describe intervention]
    L --> M[Record outcome]
    L --> N[Additional intervention]

    H --> O[Additional complication]
    D --> P[Additional procedure]
```

Each subordinate element remains associated with the particular response instance responsible for its creation.

The same definitions can therefore be reused throughout a clinical history without losing the relationships among individual observations.

---

## 7. Recursive response processing

The script architecture contains parallel processing pathways for primary questions and subordinate labels.

### Question-level processing

```text
5.000 Record Values From Question - SS Router
5.001 Record Value From Question - Write
5.002 Record Value From Question - Correct
5.003 Record Value From Question - $add
5.004 Record Values From Question Array Filter
5.005 Record Values From Question Array Write
5.006 Record Values From Question Array Correct
5.007 Record Values From Question Array $add
5.008 Record Value From Question - $is_package
5.009 Record Value From Question - $is_array
5.010 Release Globals From Question SS Router
```

### Label-level processing

```text
6.000 Record Values From Label - SS Router
6.001 Record Value From Label - Write
6.002 Record Value From Label - Correct
6.003 Record Value From Label - $add
6.004 Record Values From Label Array Filter
6.005 Record Values From Label Array Write
6.006 Record Values From Label Array Correct
6.007 Record Values From Label Array $add
6.008 Record Value From Label - $is_package
6.009 Record Value From Label - $is_array
6.010 Release Globals From Label SS Router
```

The symmetry reflects a design requirement.

A subordinate response element must be capable of supporting many of the same operations as the original question.

Both pathways contain logic for:

- Response capture.
- Input validation.
- Writing observations.
- Correcting observations.
- Evaluating trigger conditions.
- Generating dependent records.
- Processing response arrays.
- Releasing temporary application state.

A label can become the parent of another configured structure, allowing the resulting hierarchy to extend beyond the initial question.

The recovered architecture demonstrates recursive composition of response structures.

The maximum supported depth, performance characteristics and behavior under pathological configurations have not been independently established.

---

## 8. Independent repetition at multiple levels

A central objective of the application was to distinguish repetition of an entire instrument from repetition of an individual element within that instrument.

Consider a subject with the following history:

| Procedure | Complications | Corrective interventions |
| --- | ---: | ---: |
| Procedure A | 0 | 0 |
| Procedure B | 3 | 5 |
| Procedure C | 1 | 1 |
| Procedure D | 0 | 0 |

The number of complications associated with Procedure B should have no effect on the number permitted beneath Procedure C.

Similarly, the number of interventions associated with one complication should have no effect on another.

Supporting scripts include:

```text
Create New Repetition From Question

Create New Array-Repetition From Question

Create New Repetition From Label

Create New Array-Repetition From Label
```

The design permits repetitions to originate at both primary and subordinate levels.

### Definition reuse

A single configured complication structure may be instantiated repeatedly.

Each instance can retain:

- Its parent record.
- Its repetition number.
- Its recorded value.
- Its associated subordinate observations.
- Its effective status.
- Its location within the current investigation.

The resulting structure is determined by the information being collected.

---

## 9. Response arrays and conditional behavior

Research instruments frequently require the collection of several related observations in a tabular arrangement.

For example:

| Medication | Dose | Route | Adverse reaction |
| --- | ---: | --- | --- |
| Medication A | 10 mg | Oral | No |
| Medication B | 5 mg | IV | Yes |
| Medication C | 20 mg | Oral | No |

An affirmative response associated with Medication B may require additional investigation.

The resulting information must retain its relationship to Medication B.

A subject-level indication that an adverse reaction occurred would lose an important part of the clinical history.

CAN1903 includes administrative and response-processing mechanisms associated with array configuration, row selection, column definitions and conditional triggers.

Representative scripts include:

```text
Load Array Control_1

Create New Array-Repetition From Question

Create New Array-Repetition From Label

5.029 Add Array Point Trigger

5.030 Remove Column SubType Trigger

5.031 Load Row/Column Name from Column Mode Select

5.032 Record Edits to Array Label Name
```

The intended design supports conditional behavior originating within individual array structures.

The medication example illustrates the design objective. It is not a reproduced execution test of the recovered application.

---

## 10. Response identity and contextual integrity

A repeated question creates an important distinction between a question's identity and the identity of an answer.

Consider the question:

> Was an infection documented?

That same question may occur many times during a single research interview.

The answer has limited meaning without its surrounding context.

Which procedure?

Which anatomical site?

Which implant?

Which follow-up interval?

The `Records` architecture includes fields supporting the preservation of this context.

| Field | Responsibility |
| --- | --- |
| `Parent_record_fk` | Association with the parent response instance |
| `Repetition_Number` | Identification of repeated occurrences |
| `Record_Value` | Recorded observation |
| `Record_Code` | Encoded response information |
| `Record_Media` | Associated media |
| `Record_Status` | Current lifecycle state |
| `Valid_From` | Beginning of effective record interval |
| `Valid_To` | End of effective record interval |
| `Record_Comment` | Additional record information |
| `Imprecise_Date` | Accommodation of incomplete temporal information |
| `Show` | Display eligibility |
| `Nav` | Navigation eligibility |

### Illustrative record representation

| Record ID | Parent ID | Observation | Value |
| --- | --- | --- | --- |
| 100 | — | Procedure | Femoral intervention |
| 101 | 100 | Complication | Infection |
| 102 | 101 | Treatment | Antibiotic therapy |
| 103 | 101 | Follow-up | Resolved |
| 104 | 100 | Complication | Mechanical failure |
| 105 | 104 | Treatment | Revision |
| 106 | — | Procedure | Tibial intervention |
| 107 | 106 | Complication | None reported |

The example illustrates why relationships between individual observations are essential.

A flat collection of answers might preserve every observed value while losing the clinical history those values collectively describe.

---

## 11. Navigation through variable-depth structures

A configurable response hierarchy introduces a human-factors problem.

The investigator must be able to descend through several levels of conditional information, complete a subordinate structure and return to the appropriate location.

The relevance of a question may be obvious to the application while becoming increasingly difficult for the human operator to reconstruct.

The application includes dedicated navigation scripts.

```text
Nav to Reflex Label From Question

Nav to Reflex Array From Question

Nav to Reflex Label From Label

Nav to Reflex Array From Label

Nav backwards from triggered labels
```

A global navigation variable maintains contextual path information.

```text
$$path
```

Record identifiers are accumulated during navigation through subordinate structures.

The intended behavior resembles a breadcrumb stack.

```text
Subject
  → Event
    → Procedure 3
      → Complication 2
        → Intervention 1
          → Follow-up observation
```

Returning from the follow-up observation should restore the appropriate intervention context.

The operator should not have to reconstruct the hierarchy from memory.

This consideration becomes increasingly important when interviews are lengthy, interrupted or conducted across multiple sessions.

---

## 12. The harder problem — correcting the past

Generating a branching response structure is only part of the problem.

The more consequential design challenge arises when a previously recorded observation changes.

Consider a researcher reviewing an interview during which the following sequence occurred.

```text
Previous surgery?
    Yes
        Procedure recorded
            Complication recorded
                Intervention recorded
                    Follow-up recorded
```

The investigator subsequently discovers that the original procedure was attributed to the wrong subject, the wrong encounter or the wrong point in the subject's history.

The parent observation requires correction.

What should happen to its descendants?

Deleting everything introduces the possibility of losing historically significant information.

Leaving everything active introduces the possibility of retaining observations that are no longer applicable to the current record.

Rebuilding every dependent structure introduces unnecessary work when portions of the original information remain valid.

The application explicitly acknowledges this problem.

One of the original correction dialogs reads:

> You've changed your recorded answer - this could affect the logic for follow-up questions...continue?

### Comparing previous and current conditions

The recovered scripts evaluate previously active and currently applicable trigger conditions.

Relevant variables include:

```text
$triggered_now_label_pk
$triggered_prev_value_pk
$add
$switch
$kill
```

These mechanisms reflect three principal cases.

| Previous condition | Current condition | Intended operation |
| --- | --- | --- |
| Inactive | Active | Generate required subordinate records |
| Active | Active | Preserve applicable dependent records and update associations |
| Active | Inactive | Retire dependent observations |

A fourth condition, inactive before and after the correction, requires no new dependent structure.

```mermaid
flowchart TD
    A[Previously recorded answer] --> B[Corrected answer]
    B --> C[Compare previous and current trigger conditions]

    C --> D[Newly applicable]
    C --> E[Still applicable]
    C --> F[No longer applicable]
    C --> G[Unchanged and inactive]

    D --> H[Create subordinate records]
    E --> I[Preserve applicable observations]
    F --> J[Retire affected records]
    G --> K[No additional action]

    J --> L[Evaluate dependent descendants]
    L --> M[Update active record hierarchy]
    H --> M
    I --> M
    K --> M
```

The objective is to preserve relevant observations while maintaining consistency between the current answers and the structures those answers support.

This behavior warrants particular examination in any subsequent functional validation.

---

## 13. Temporal record management

The response architecture incorporates effective timestamps and record status.

The recovered script logic indicates the following record lifecycle.

| Status | Interpretation |
| ---: | --- |
| 1 | Created, awaiting response |
| 2 | Active recorded observation |
| 3 | Retired or superseded observation |

When an existing response is corrected, the application contains logic for retiring the original version.

Conceptually:

```text
Original observation

    Valid_To        = Current timestamp
    Record_Status   = 3
    Record_Comment  = "Corrected"
    Show            = Inactive
    Nav             = Inactive
```

A replacement observation receives a new effective interval.

```text
Replacement observation

    Valid_From      = Current timestamp
    Valid_To        = 12/31/2100 11:59:59 PM
    Record_Status   = 2
    Show            = Active
    Nav             = Active
```

The distant future timestamp represents an open effective interval in the recovered implementation.

### Illustrative history

| Observation | Value | Valid from | Valid to | Status |
| --- | --- | --- | --- | --- |
| Original | Yes | T1 | T2 | Retired |
| Correction | No | T2 | Open | Active |

This approach permits a distinction between the information previously recorded and the information currently considered active.

Preserving historical information is especially important when clinical interpretations evolve or retrospective documentation requires correction.

### Important limitation

Temporal record preservation is one component of research data integrity.

A complete regulatory audit trail would require additional controls governing attribution, authorization, timestamps, record modification, audit accessibility, reason capture and protection against alteration.

Regulatory compliance has not been established for this prototype.

---

## 14. Cascading invalidation of dependent records

One of the original application scripts carries a somewhat informal name.

```text
7.000 Whack Orphan Records
```

Its responsibility concerns a serious information integrity problem.

A correction may invalidate an immediate subordinate record.

Retiring that subordinate record may invalidate additional observations associated with it.

Those observations may themselves possess descendants.

The recovered script repeatedly searches for active records whose parent relationships are no longer valid.

### Simplified pseudocode

```text
REPEAT

    Find active records
    where Orphan_Record = 1

    IF no qualifying records remain
        EXIT

    FOR EACH qualifying record

        Set Valid_To to current timestamp

        Set Record_Status to 3

        Set Record_Comment to
            "Parent Record Corrected"

        Remove from active display

        Remove from active navigation

    END FOR

END REPEAT
```

The repeated evaluation is intentional.

A single pass may identify only the first generation of invalidated observations.

Subsequent passes can identify additional descendants whose parent records have recently become inactive.

### Illustrative correction

```mermaid
flowchart TD
    A[Original affirmative response] --> B[Dependent observation]
    B --> C[Dependent intervention]
    C --> D[Dependent follow-up]

    E[Corrected negative response] -. supersedes .-> A

    A -. retirement affects .-> B
    B -. retirement affects .-> C
    C -. retirement affects .-> D

    style E fill:#d9ead3,stroke:#38761d,color:#000
    style A fill:#f4cccc,stroke:#990000,color:#000
    style B fill:#f4cccc,stroke:#990000,color:#000
    style C fill:#f4cccc,stroke:#990000,color:#000
    style D fill:#f4cccc,stroke:#990000,color:#000
```

The intended result is a consistent active hierarchy accompanied by retained historical observations.

This is a form of cascading logical invalidation.

The implementation requires further testing to establish termination, transaction safety, performance and correct behavior across complex hierarchies.

---

## 15. Imprecise clinical dates

Retrospective clinical investigations introduce an additional problem.

Subjects frequently remember events without remembering their exact dates.

Examples include:

- Surgery sometime in 2014.
- A fracture during the summer of a particular year.
- Treatment beginning around the age of seven.
- An intervention performed during early childhood.

A collection instrument that requires a complete calendar date may pressure the investigator to introduce precision that the original information does not possess.

The recovered application includes an `Imprecise_Date` field and associated response-processing logic.

This reflects an intention to accommodate uncertainty in historical clinical information.

The full behavior of incomplete date representation, validation and downstream export requires examination.

The broader design principle is important.

The precision of stored information should remain consistent with the precision of the available evidence.

---

## 16. The administrative environment

CAN1903 includes an administrative interface intended to support the construction and maintenance of research instruments.

The Database Design Report documents scripts associated with:

- Project creation.
- Section creation.
- Question configuration.
- Label construction.
- Subordinate label construction.
- Reordering.
- Control selection.
- Trigger definition.
- Trigger validation.
- Repetition configuration.
- Array configuration.
- Row and column definition.
- Navigation between administrative levels.

The objective was to allow investigators or designated administrators to configure research instruments without repeatedly modifying the underlying database schema.

### Configuration changes and downstream consequences

The application also contains warnings concerning changes to previously established conditional structures.

One administrative warning states:

> Remove Trigger? Dependent structures will be orphaned…continue?

Other warnings address changes to control types and the potential consequences for subordinate structures.

These dialogs reflect an important distinction between editing a questionnaire and modifying the definition of an executing information system.

Once an instrument has generated recorded observations, changes to its definition may affect the interpretation of existing information.

A production implementation would require explicit instrument versioning, migration rules and defined restrictions on changes to active research protocols.

---

## 17. Technology selection

### Claris FileMaker

FileMaker provided a development environment in which relational modeling, graphical interface construction, scripting, calculations and application state management could be explored together.

For an independent developer investigating the interaction between clinical requirements and information architecture, the platform offered several practical advantages:

- Rapid construction of working interfaces.
- Immediate evaluation of relational structures.
- Integrated scripting and calculation environments.
- Interactive exploration of user workflows.
- Efficient modification of provisional designs.
- Generation of detailed Database Design Reports.

The platform allowed attention to remain focused on the behavior of the research instrument.

The underlying architectural concepts are transferable to other development environments.

They include:

- Metadata-driven form construction.
- Hierarchical response instances.
- Conditional evaluation.
- Dynamic record creation.
- Effective-dated observations.
- Dependency management.
- Context-preserving navigation.

### Historical implementation considerations

The recovered application also contains characteristics that warrant reconsideration during any contemporary redevelopment.

These include:

- Extensive use of global application variables.
- Parallel processing pathways for similar operations.
- Layout-dependent scripting.
- Script-driven navigation.
- Repeated searches during dependency evaluation.
- A substantial custom function library.

These mechanisms should be examined in the context of concurrency, testing, maintainability and application scale.

---

## 18. Repository contents and technical examination

The principal surviving technical artifact is a FileMaker Database Design Report.

The DDR provides an inspectable representation of the application's internal structure without requiring a running FileMaker installation.

The recovered report directory contains:

```text
CAN1903Home2_ddr/
├── index.html
├── CAN1903Home2.html
├── CAN1903Home2_n.html
└── Styles.css
```

### Viewing the report

Download the repository and preserve the directory structure.

Open the report's `index.html` in a local browser.

The primary report can also be examined directly through `CAN1903Home2.html`.

GitHub's standard source viewer may display the underlying HTML instead of rendering the original report interface.

### Suggested examination sequence

| Step | DDR component | What to examine |
| ---: | --- | --- |
| 1 | Tables | Separation of instrument definitions and observations |
| 2 | Fields | Question, Labels and Records structures |
| 3 | Relationships | Context-specific table occurrences |
| 4 | Layouts | Administrative and data collection interfaces |
| 5 | Question scripts | Primary response processing |
| 6 | Label scripts | Subordinate response processing |
| 7 | Repetition scripts | Independent creation of response instances |
| 8 | Trigger scripts | Conditional generation of subordinate structures |
| 9 | Correction scripts | Historical preservation and dependency reconciliation |
| 10 | Orphan record script | Cascading retirement of invalidated descendants |
| 11 | Custom functions | Supporting abstractions and calculation mechanisms |

### Selected scripts of particular interest

```text
5.000 Record Values From Question - SS Router

5.002 Record Value From Question - Correct

5.003 Record Value From Question - $add

6.000 Record Values From Label - SS Router

6.001 Record Value From Label - Write

6.002 Record Value From Label - Correct

6.003 Record Value From Label - $add

7.000 Whack Orphan Records

Create New Repetition From Label

Create New Array-Repetition From Label

Nav to Reflex Label From Label

Nav to Reflex Array From Label

Nav backwards from triggered labels

5.029 Add Array Point Trigger
```

The DDR permits examination of design intent, source logic and structural relationships.

It does not independently demonstrate runtime correctness.

---

## 19. Design tradeoffs and unresolved engineering questions

The flexibility of a configurable hierarchical instrument introduces substantial engineering obligations.

Several deserve explicit consideration.

### Administrative complexity

A system capable of expressing deeply nested conditional relationships may become difficult for an investigator to configure correctly.

An instrument designer requires mechanisms for detecting:

- Unreachable questions.
- Conflicting trigger conditions.
- Circular dependencies.
- Incomplete branches.
- Ambiguous response definitions.
- Invalid repetitions.

### Data extraction and statistical analysis

Flexibility during collection can transfer complexity to downstream analysis.

A research application must eventually support reproducible extraction into representations suitable for statistical processing.

For a hierarchical model, this raises questions concerning:

- Flattening policies.
- Preservation of repetition identifiers.
- Parent-child relationships.
- Multiple observational units.
- Missingness.
- Inapplicable observations.
- Historical corrections.
- Instrument version compatibility.

An instrument that captures complex information successfully must also make that information available for meaningful analysis.

### Historical reconstruction

A complete historical representation may require versioning instrument definitions as well as recorded responses.

Retaining an old answer has limited value if the question, available response categories or triggering conditions have subsequently changed without preserving their prior definitions.

### Transactional integrity

A correction can affect multiple related records.

An interrupted operation must not leave the investigation in a partially corrected state.

A production implementation would require a defined transaction model and recovery strategy.

### Concurrent access

Multiple investigators may need to review or update related information.

Record locking, conflict detection, session isolation and concurrent modification of related structures require deliberate testing.

### Hierarchical limitations

Some clinical relationships are more complicated than a strict parent-child hierarchy.

A single complication may be associated with multiple procedures.

A single corrective intervention may address multiple complications.

A subsequent procedure may revise several earlier interventions simultaneously.

These scenarios introduce many-to-many relationships that warrant additional architectural consideration.

### Long-term maintainability

Equivalent processing pathways at multiple hierarchy levels can introduce duplicated logic and inconsistent behavior.

A contemporary implementation could investigate a unified processing engine operating on generalized response definitions and instances.

These questions form part of the continuing technical interest of the project.

---

## 20. Proposed functional validation

The following scenarios illustrate a possible validation strategy for a recovered or reconstructed implementation.

| Test | Scenario | Expected behavior |
| --- | --- | --- |
| T01 | Subject reports no previous surgery | No dependent procedure structures generated |
| T02 | Subject reports one procedure | Appropriate procedure structure instantiated |
| T03 | Subject reports multiple procedures | Independent procedure instances retained |
| T04 | Two procedures contain identical complications | Complications retain distinct parent identities |
| T05 | One complication requires multiple treatments | Independent subordinate repetitions preserved |
| T06 | Previously negative answer becomes affirmative | Newly applicable branches generated |
| T07 | Previously affirmative answer becomes negative | Inapplicable dependent records retired |
| T08 | Parent correction leaves a branch applicable | Relevant existing observations preserved |
| T09 | Multi-generation correction | Invalid descendants identified and retired |
| T10 | Operator navigates backward through several levels | Correct parent context restored |
| T11 | Subject provides incomplete date | Unsupported temporal precision avoided |
| T12 | Array element activates a trigger | Dependent information associated with the correct array instance |
| T13 | Correction interrupted during execution | Consistent recoverable state maintained |
| T14 | Two investigators edit related information | Conflicting changes detected or controlled |
| T15 | Instrument definition changes during active research | Historical meaning preserved |
| T16 | Historical data extract requested | Appropriate observation versions reconstructed |
| T17 | Administrator defines a cyclic trigger | Invalid structure rejected or execution safely bounded |
| T18 | Large response hierarchy generated | Navigation and correction remain performant |

These are proposed tests.

Their inclusion does not imply that the historical application passed them.

---

## 21. Historical context and relationship to REDCap

CAN1903 originated in response to difficulties encountered by a particular research team working within a particular REDCap environment.

The project provided an opportunity to explore alternative approaches to nested repetition, conditional record generation and preservation of clinical relationships.

The development artifact should be interpreted within that historical context.

No claim is made that contemporary REDCap installations, external modules or other research data collection platforms are incapable of addressing comparable requirements.

The enduring technical question concerns the representation of clinical information whose eventual structure cannot be completely anticipated during instrument design.

---

## 22. Subsequent relevance

The architectural problem explored in CAN1903 extends beyond clinical research.

Many investigations begin with a known set of general questions and acquire their detailed structure through the information supplied by the subject.

Examples include:

- Patient histories.
- Adverse event investigations.
- Equipment failure analysis.
- Quality assurance investigations.
- Regulatory assessments.
- Incident reconstruction.
- Professional competency evaluation.
- Evidence-based employment assessment.

In each case, an initial observation may generate additional questions.

Subsequent information may establish relationships that were previously unknown.

Corrections may invalidate earlier conclusions.

The investigation must retain sufficient context to explain how a particular observation or conclusion became part of the record.

### An unexpected connection

Years after developing CAN1903, I began exploring an unrelated question concerning professional recruitment.

Could an extended, evidence-based investigation of a candidate's professional history reveal capabilities and concerns that conventional résumé screening routinely overlooks?

That investigation became the basis of a separate project, Candid_ATE.

During the exploratory assessment, an initial discussion of professional accomplishments prompted additional questions, the recovery of forgotten technical artifacts, subsequent examination of those artifacts and revisions to earlier conclusions.

One of the recovered artifacts was CAN1903 itself.

The structural similarities became apparent.

| Clinical research instrument | Professional assessment |
| --- | --- |
| Research subject | Applicant |
| Clinical event | Professional experience |
| Parent observation | Initial professional assertion |
| Reflex question | Investigative follow-up |
| Repeated observation | Related accomplishments |
| Supporting clinical documentation | Professional evidence |
| Corrected observation | Revised factual assertion |
| Dependent observation | Derived assessment conclusion |
| Historical validity | Assessment revision history |

The instrument developed to investigate one class of complex histories had become evidence uncovered during the investigation of another.

In both circumstances, the investigator could establish the general subject of the inquiry.

The subject supplied the information that determined the eventual shape of the investigation.

---

## 23. Project limitations

CAN1903 is presented as a historical development prototype and architectural work sample.

The following have not been independently established:

- Complete functional coverage.
- Production deployment.
- Clinical research validation.
- Regulatory compliance.
- Security certification.
- Concurrent-user reliability.
- Performance at institutional scale.
- Compatibility with contemporary FileMaker versions.
- Completeness of historical documentation.
- Suitability for the collection of identifiable clinical information.

No clinical decisions should be based upon this historical implementation.

Any future development involving human subjects or protected information would require appropriate institutional authorization, information governance, validation and security review.

---

## 24. Why preserve this project?

Software developed in the course of solving an immediate operational problem can outlive the circumstances that prompted its creation.

The original research question, the available development tools and the institutional environment may change.

The design problem may remain.

CAN1903 is preserved because it represents an investigation into several questions that continue to interest me.

How much of an information system must be defined before its users begin supplying information?

How much structure can emerge during the investigation itself?

How should a system preserve the relationships between observations whose existence could not be anticipated?

What happens when an earlier answer changes?

And how much of the apparent simplicity of a dataset is attributable to the simplicity of the phenomenon under examination, rather than the limitations of the instrument used to examine it?

---

*Historical application architecture and development by Kirk A. Ryan.*

*Documentation reconstructed from surviving application design materials, historical recollection and AI-assisted examination.*

---

> The investigator defines the questions.
>
> The subject determines the shape of the investigation.

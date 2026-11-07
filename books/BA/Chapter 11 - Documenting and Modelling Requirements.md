# Chapter 11: Documenting and Modelling Requirements

Requirements define what a business solution should provide, how well it should perform, and the constraints it must satisfy. A stakeholder's request is a candidate requirement, subject to analysis before inclusion. Requirements can concern software, processes, people, organisational arrangements, or outsourced services.

Poorly defined requirements can produce solutions that function correctly but fail to meet business needs. Common problems include ambiguity, omissions, duplication, conflicts, inconsistent detail, and premature commitment to a particular technical solution. Stakeholders may also assume shared knowledge that has never been established. Effective requirements work combines investigation, analytical judgement, and clear communication.

## A flexible requirements framework

Requirements engineering provides five connected activities for establishing a dependable understanding of business needs.

| Activity | Purpose |
| --- | --- |
| Elicitation | Draws out requirements and uncovers information that stakeholders may struggle to express. |
| Analysis | Clarifies requirements, removes duplication, resolves conflicts, assesses feasibility, and establishes priorities. |
| Documentation | Records requirements through prose and models at an appropriate level of detail. |
| Validation | Checks that requirements meet the necessary quality standard. |
| Management | Controls changes and maintains links between requirements, their sources, and related work. |

These activities interact throughout the work. Analysis exposes gaps that require further elicitation. Validation can reveal errors that require renewed analysis. Documentation and management support this continuing process.

The framework applies to linear, incremental, and Agile development. Its application depends on organisational standards, project risks, solution complexity, and delivery arrangements. A strategically important legacy replacement may require extensive definition before development. An evolving product may begin with outline requirements in a backlog of potential work, with selected items elaborated when needed.

The depth of definition also varies within a project. Straightforward features can be clarified through discussion, while complex rules may need models and detailed analysis. Distributed or outsourced teams may require more explicit documentation to maintain shared understanding. Flexibility concerns how the activities are performed, rather than whether they are needed.

An iteration is a defined period of work, sometimes called a sprint. An increment is a partial product ready for release into a live or test environment. Incremental delivery can therefore involve repeated iterations of requirements analysis and development.

High-level requirements provide direction under every approach. Complex business rules or access restrictions may still need early detail in an Agile project. Purchased software requires enough definition to assess its fit with business needs and identify necessary customisation. Every approach also needs to preserve the coherence of the overall solution.

## Direction and responsibilities

A project needs a clear intended outcome and agreed boundaries. Terms of reference or a project initiation document can establish objectives, scope, constraints, authority, and resources. Dependencies, assumptions, and external influences may also require explicit treatment. This shared context helps prevent uncontrolled expansion of scope.

The sponsor provides resources, authorises the work, resolves escalated conflicts, accepts deliverables, and remains accountable for the intended business benefits. A product owner maintains the backlog, sets priorities, and makes product decisions on behalf of the organisation. Domain experts contribute specialist knowledge, while business staff explain current operations, difficulties, and practical needs. Managers and specialists may help define requirements such as data retention. Customer research can supplement staff accounts of customer needs.

Business analysts lead the investigation and definition of requirements. Their role includes finding root causes, exploring exceptions, and selecting suitable techniques. Project managers coordinate delivery within agreed constraints. Developers assess technical feasibility and build the software. Testers identify defects and check expected behaviour, although testing cannot guarantee an error-free product. Architects help maintain consistency with organisational and technical standards.

Roles may overlap, but requirements analysis still needs specialist skills. External experts can provide fresh perspectives while lacking knowledge of local culture or practices. Knowledge transfer helps retain their contribution after an engagement ends.

## Requirement types and relationships

Four main types organise requirements and help reveal omissions.

| Type | Scope |
| --- | --- |
| General | Business objectives, budgets, timescales, policies, continuity, legal obligations, branding, culture, and language. |
| Technical | Organisational standards and constraints for hardware, software, information exchange, and internet services. |
| Functional | Capabilities such as entering, maintaining, processing, retrieving, and reporting information. |
| Non-functional | Quality and service expectations, including performance, security, availability, usability, accessibility, and capacity. |

General requirements can apply across projects or programs. Policies on sustainability and inclusion, for example, can create specific requirements for information handling and access. Technical requirements establish the infrastructure within which a solution must operate.

Business continuity requirements address both prevention and incident management. Risk assessment identifies ways to reduce disruption, while contingency planning establishes responses when disruption occurs. These requirements may lead to backup arrangements or duplicated operations. Branding and language policies also influence practical details, such as consistent presentation, supported languages, and translation arrangements across customer communications and systems.

Functional requirements describe capabilities that may be delivered through software or changes to work practices. A process change may meet a need more economically than a new software feature.

Requirements form a hierarchy linked to organisational strategy, objectives, and performance measures. A broad obligation to protect personal information can generate requirements for maintaining customer records, restricting access, retaining information, and recovering lost data. Some quality requirements apply to one function, while others apply across the solution.

These connections establish traceability: an explanation of where a requirement came from and how it relates to other needs. Traceability supports prioritisation and change assessment. A change to one requirement may affect several others, so its wider consequences and costs need consideration.

## Quality, interfaces, and transition

Non-functional requirements need precise definition because a solution can provide the requested features while remaining unusable, insecure, or unable to handle demand.

- Performance specifies acceptable processing and response times under stated conditions. A maximum transaction time is testable, while a request for fast processing is not sufficiently precise. Normal and peak workloads may require different limits.
- Security defines protection for information and other assets. It includes people, physical premises, equipment, networks, applications, and data. It applies to structured records and unstructured information, such as financial reports and product designs. Protection levels can differ according to the sensitivity of the information, so a single general security statement may encompass several distinct requirements that need detailed analysis.
- Access permissions identify which people or roles may use particular resources. Permissions may need definition at the level of individual rooms, folders, or records.
- Backup and recovery specify how information is protected against loss and restored when necessary.
- Archiving and retention establish how long information is kept, how it is stored, and how it is disposed of.
- Robustness defines acceptable behaviour during unexpected conditions and arrangements for investigating and correcting problems.
- Availability specifies when services must operate and how interruptions are communicated or managed.
- Usability concerns learning, efficient task completion, remembering how to use the system, satisfaction, and errors.
- Accessibility addresses barriers affecting people with cognitive, physical or motor, hearing, or visual disabilities.
- Capacity and scalability define expected volumes of information, transactions, and users, together with the ability to accommodate growth.

Leaving these requirements vague or addressing them late can cause disruption and expensive redesign.

For example, a performance requirement might allow eight seconds for a transaction under normal conditions and 15 seconds during peak demand. The stated conditions and limits provide a concrete basis for testing.

User interface requirements describe interactions with software, including layouts, navigation, terminology, and presentation standards. They connect branding with accessibility and usability.

Transition requirements address the move to the new solution. They include data migration and conversion, communication, documentation, training, continuity arrangements, and release planning. These needs extend beyond the features of the finished product.

## Discovering explicit and tacit knowledge

Elicitation is an active investigation. Stakeholders can explain much of their work, but they may struggle to describe unfamiliar possibilities, complex decisions, or actions performed automatically. Analysts help them visualise alternatives and distinguish business needs from preferences.

Workshops bring perspectives together and support discovery, conflict resolution, and prototype review. Interviews provide structured discussions of goals and operational needs. Existing documents, reports, forms, and screens reveal procedures, information requirements, and business rules. Their analysis also prompts questions about practices that may need to change.

Models and visualisations make relationships easier to examine. Process models describe activities, data models clarify information, and use case models represent interactions with a solution. Analysis of critical success factors connects performance measures with reporting needs.

Scenario analysis follows a transaction through its steps, including exceptions and alternative outcomes. Storytelling explores experience that formal procedures may omit. Prototypes and wireframes allow stakeholders to examine possible screens, reports, and interactions, revealing missing requirements and misunderstandings.

Explicit knowledge can be readily described. Tacit knowledge consists of skills, assumptions, and understanding that people use without fully articulating them. Staff may omit a procedure because it seems obvious, use terminology without explaining it, or make experienced judgements whose reasoning is difficult to reconstruct. An analyst's silence may be mistaken for understanding.

Observation and shadowing reveal how work is actually performed. Protocol analysis asks a person to perform a task in steps while explaining each action. Repetition can expose details omitted initially. Role-play, scenarios, and prototypes help people examine unfamiliar situations. Decision tables can clarify the conditions behind complex judgements.

Tacit knowledge also exists in organisational culture, informal networks, shared history, and communication norms. Stories about earlier projects may reveal useful lessons. Different teams may follow practices that do not appear in organisation-wide procedures. Staff may also offer an idealised account of operations, particularly if analysts are seen as management representatives. Working relationships and direct observation can support a fuller understanding.

No single technique resolves every knowledge gap. Analysts combine methods, record what they learn, check their understanding, and share it with the project team.

When an organisation enters a new business area, existing procedures may offer little guidance. Conceptual models, brainstorming, and prototypes can help stakeholders imagine possible operations. Cultural or language differences can also prevent shared understanding. Where ordinary discussion is insufficient, an extended study of working practices may be needed to uncover assumptions about communication and behaviour.

## Developing clear requirements

Initial discussions produce a mixture of problems, proposed features, and preferred solutions. A preliminary list captures these contributions and their sources without treating them as approved requirements. Entries may later become catalogue records, user stories, or models. User stories briefly describe capabilities sought by users. Review by another analyst can reveal questions missed during the original discussion.

Analysis brings these varied perspectives into a coherent set. Grouping requirements by type, business area, activity, or use case makes gaps and relationships easier to detect. Models provide further checks for completeness and consistency.

Each requirement needs examination for several qualities:

- Atomicity: Each statement describes a distinct requirement. Creating, changing, and cancelling a booking are separate capabilities with potentially different priorities and acceptance criteria.
- Relevance: The requirement supports business objectives, remains within scope, and addresses an underlying need rather than an unexplained symptom.
- Feasibility: The requirement is technically achievable, acceptable to the business, and financially justified.
- Consistency: It neither contradicts nor unnecessarily duplicates another requirement. Overlaps require consolidation or clearer separation.
- Clarity: Precise language conveys the intended meaning without unexplained jargon or vague qualifications.
- Conciseness: The statement stays focused, with detailed conditions recorded separately where appropriate.
- Correctness: The statement accurately expresses what is required.
- Testability: Defined conditions allow the team to establish whether the requirement has been fulfilled.
- Traceability: Its source, relevant stakeholders, and necessary relationships can be identified.

Technical feasibility includes whether available technology can support expected usage, security, and reliability. Business feasibility considers strategic alignment and acceptance within the organisational culture. Financial feasibility compares expected benefits with expenditure and available funding. A desirable feature can still be unsuitable if these conditions cannot be met.

Conflicts may reflect different operational perspectives or competing interests. Analysts help negotiate agreement, using business objectives to assess alternatives. Unresolved decisions may require the product owner, sponsor, or another authorised body.

Analysis also separates needs from proposed implementation. A request for printed delivery lists may express a need to identify expected deliveries within a stated period. Establishing that need leaves room to assess different ways of supplying the information. Similarly, inaccurate stock levels describe a problem whose cause may lie in people, processes, or software.

Apparent conflicts also need investigation before judgement. Automatic calculation of stock reorder quantities and a request for manual adjustment could conflict, or they could describe a valid exception. Clarifying calculation rules, triggers, and the circumstances of an override establishes what is actually required. Such detail may belong in supporting models rather than an overloaded requirement statement.

A shared glossary helps prevent misunderstandings when departments use different terms for the same concept or the same term for different concepts. Business staff and developers need to compare their interpretations, rather than assume agreement.

The INVEST framework provides related checks for user stories: independent, negotiable, valuable, estimatable, small, and testable. A story needs enough definition to support discussion, planning, development, and acceptance without prematurely fixing every detail.

Analysis can lead to acceptance, rewriting, merging, splitting, or further investigation. The required detail depends on the next use of the requirement, but ambiguity and unresolved conflict undermine readiness under any delivery approach.

## Priorities and incremental delivery

Priorities connect requirements with available time, resources, and business value. Simple categories can work if their meanings are agreed. MoSCoW distinguishes four levels for planning delivery.

| Priority | Meaning |
| --- | --- |
| Must have | Essential to the current increment. Its absence makes that increment unacceptable. |
| Should have | Required for the solution, but capable of short-term deferral to a later increment. |
| Could have | Desirable, but the solution remains acceptable without it. |
| Want to have, but will not have this time | Deferred for later consideration because of timing, dependencies, or future needs. |

Requirements can be developed in slices. One approach applies elicitation, analysis, validation, documentation, and management to a selected subset before progressing to others. This avoids extensive early elaboration of requirements whose delivery is distant or uncertain.

Another approach divides a complex requirement into scenarios. A frequent transaction path may be delivered before a rare exception where the business can accept that arrangement. Deferred cases may require agreed manual handling. Priorities and circumstances determine whether such treatment is suitable.

Slicing changes the timing and scope of analysis without removing the need for clear requirements. Each increment still needs to fit the overall solution and its dependencies.

Analysis can begin as soon as useful information is available. It need not wait for elicitation to finish, because questions uncovered during analysis help guide the next discussions. Lower-priority requirements can remain at an outline level until their delivery approaches.

## Business rules

Business rules govern permitted actions, decisions, and calculations. They may be explicit, embedded in software, or taken for granted by experienced staff. Requirements analysis makes these rules visible.

Constraints define what is allowed or prohibited, such as an age restriction or a limit on simultaneous rentals. Clear statements can express action restrictions, while data models and definitions can represent information constraints.

For data, a matrix can identify permitted creation, reading, updating, and deletion. This makes restrictions visible alongside the information structure. For actions, a precise statement of age, status, or another criterion may be sufficient.

Operational guidance determines how decisions are made or transactions proceed. Identity checks, complaint handling, and commission calculations are examples. Process models, activity diagrams, decision tables, and matrices can express decision conditions. Formulae, structured English, and pseudocode can describe calculations.

The chosen representation needs to expose the relevant conditions clearly enough for stakeholders to check them and for the solution to implement them consistently.

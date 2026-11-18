# Chapter 10: Establishing the Requirements

Requirements define the features, characteristics, and constraints that a business solution needs to address. They establish what the solution should provide and how well it should perform. Stakeholders propose requirements, which are analysed before decisions are made about their inclusion.

Requirements apply to changes in processes, services, and technology. A business need may be met through new software, a purchased package, an outsourced service, or changes to working practices. Effective analysis establishes the need before selecting the response.

Poor requirements can produce technically correct solutions that fail to meet business objectives. Common problems include ambiguity, duplication, conflict, missing information, inconsistent detail, and statements that cannot be tested. Stakeholders may also assume shared knowledge or describe preferred solutions without explaining the underlying problem.

## The requirements engineering framework

Requirements engineering provides a disciplined approach to understanding and defining needs through five connected activities.

| Activity | Purpose |
| --- | --- |
| Elicitation | Draw out stakeholders' needs, knowledge, and expectations. |
| Analysis | Clarify requirements, resolve conflicts, assess feasibility, and establish priorities. |
| Documentation | Record requirements in text and models at an appropriate level of detail. |
| Validation | Check that requirements meet the required quality standard. |
| Management | Control changes and maintain traceability. |

Elicitation encourages discovery, while analysis evaluates what has emerged. Analysis exposes gaps requiring further investigation. Validation can reveal errors that prompt more analysis or elicitation. Documentation and management support this continuing process.

The framework applies whether requirements are recorded in a formal specification or a product backlog. Flexibility concerns how the activities are performed, rather than whether they occur. The organisation still needs confidence that selected requirements are understood and support the intended outcome.

Well-defined requirements are clear, correct, relevant, and coherent. They do not always need exhaustive detail. The approach depends on organisational standards, project constraints, requirement complexity, and the nature of the proposed change.

The scope of change can extend beyond technology to roles, management structures, and organisational culture. A small enhancement to an existing system may therefore require a different approach from a new service or a major transformation. Requirements work needs to reflect the full business change and the constraints of existing systems.

Projects involving extensive regulation, critical operations, or replacement of essential legacy systems may need detailed requirements before development begins. Incremental delivery can begin with an outline, elaborating selected requirements as needed. Agile projects commonly record initial requirements in a backlog and develop detail through collaboration and prototyping.

An iteration is a defined period of work by an allocated team. An increment is a partial product ready for release into a test or live environment. Requirements developed across iterations must remain compatible with one another and the overall architecture.

Clear high-level requirements provide direction under every approach. Complex business rules or access controls may require early detail even in Agile projects. Purchased software requires enough specification to assess business fit and identify customisation needs.

## Direction and responsibilities

A project needs an agreed outcome and clear boundaries to prevent uncontrolled expansion of scope. Terms of reference or a project initiation document can establish objectives, scope, constraints, authority, and resources, summarised by OSCAR. Dependencies, assumptions, and external influences may also need definition.

Requirements work combines business knowledge, analytical skills, and delivery expertise.

- The project sponsor secures resources, approves requirements where necessary, resolves escalated disputes, accepts deliverables, and remains accountable for agreed business benefits.
- The product owner manages the backlog, aligns priorities with business needs, and makes authorised decisions about iterations and releases.
- Domain experts contribute specialist knowledge. External experts can offer wider experience but may lack local understanding, making knowledge transfer and collaboration with internal staff important.
- Business staff explain current work, practical problems, and needed capabilities. Managers and specialists contribute decisions about policies and service levels. Customer research can supplement staff accounts of customer needs.
- The project manager organises tasks, resources, dependencies, and progress within agreed constraints.
- Business analysts investigate underlying problems, elicit needs, and develop coherent requirements using suitable techniques.
- Developers assess technical feasibility and build solutions and prototypes. Testers seek defects, while architects support compliance with architectural principles.

Roles may overlap, but responsibilities require appropriate expertise and authority. Testing provides evidence about quality without guaranteeing that software is free of errors.

## Types of requirement

Four broad categories help organise requirements and expose omissions.

### General requirements

General requirements establish business policies, standards, and constraints. They cover budgets, timescales, resources, business continuity, legal obligations, branding, organisational culture, and language. Environmental and inclusion policies can also generate requirements for processes and systems.

Business continuity includes preventing disruption and managing its effects through contingency arrangements. Branding and language requirements establish consistent communication and presentation. Broad policies often generate more specific functional and non-functional requirements.

For example, an environmental policy can influence unnecessary data collection, information retention, and printing. Inclusion policies can affect customer communication and access to services. A broad commitment therefore needs translation into specific behaviours and controls that individual processes and systems can provide.

### Technical requirements

Technical requirements establish organisational constraints on hardware, software, interoperability, and internet services. They define the infrastructure and standards within which a solution operates, including equipment, operating systems, applications, data exchange, cloud services, and supported browsers.

### Functional requirements

Functional requirements describe capabilities such as data entry, maintenance, processing, retrieval, and reporting. Some can be delivered through process changes rather than software. Where a feature is too costly or time-consuming, alternative ways of meeting the need may be considered.

The necessary detail depends on complexity and delivery arrangements. Simple functions may become clear through discussion, while complex rules require closer analysis and suitable models.

### Non-functional requirements

Non-functional requirements define service quality and operating conditions. They need early attention because weaknesses in security, capacity, availability, or usability can undermine an otherwise functional solution.

| Category | What needs definition |
| --- | --- |
| Performance | Transaction completion times under specified workloads. |
| Security | Protection for information, people, systems, equipment, and physical environments. |
| Access permissions | Which people or roles may access particular resources and under what restrictions. |
| Backup and recovery | Protection against information loss and arrangements for restoration. |
| Archiving and retention | Storage periods, archiving methods, and disposal arrangements. |
| Robustness | Behaviour under unexpected conditions and arrangements for investigating and correcting problems. |
| Availability | Required operating periods and arrangements when services are unavailable. |
| Usability | Ease of learning, efficiency, memorability, satisfaction, and avoidance of errors. |
| Accessibility | Access for people with cognitive, physical, hearing, or visual disabilities. |
| Capacity and scalability | Supported data volumes, transactions, and users, including anticipated growth. |

These requirements need precise, testable definitions. A request for fast processing is insufficient. A completion limit of eight seconds under normal conditions and 15 seconds during high demand provides a clearer basis for testing, provided those workloads are defined.

Security extends beyond software and includes confidential documents, intellectual property, premises, and staff practices. Access permissions may require controls at individual room, folder, or document level. Retention decisions can require management and specialist input.

Availability may differ between components. A continuously available online service can coexist with a telephone service operating during specified hours. Requirements need to describe these distinctions and any alternative arrangements, such as recorded information outside staffed hours.

Usability is especially significant for customers who receive no training. Accessibility requires explicit consideration of different needs and appropriate assistive technologies or physical facilities.

### Interfaces and transition

User interface requirements define interactions with software, including layout, navigation, terminology, help, branding, accessibility, and usability standards.

Transition requirements cover the move to the new solution. They include data migration and conversion, communication, documentation, training, continuity arrangements, customer service, and release strategies.

## Connecting requirements to business objectives

Requirements form a hierarchy linked to organisational values, strategy, objectives, and performance measures. General and technical requirements provide context for detailed functional and non-functional requirements.

For example, an obligation to protect personal information can generate requirements for recording customer details, restricting access, retaining records, and recovering lost data. A non-functional requirement may apply to several functions, while an individual function may have several quality requirements.

Traceability preserves these relationships and connects requirements to their sources. It supports prioritisation, delivery planning, and decisions about removal. It also exposes the wider effects of proposed changes. Altering one requirement may affect several others, so dependencies and costs need assessment before approval.

## Eliciting needs and knowledge

Elicitation actively uncovers requirements through investigation and collaboration. Stakeholders cannot always describe a complete future solution, particularly when working practices are familiar or the proposed activity is new. Analysts help them explore possibilities and distinguish business needs from preferences.

Different techniques expose different kinds of information.

- Workshops bring stakeholders together to identify needs, explore difficult topics, resolve differences, and evaluate prototypes.
- Interviews provide structured discussions of business goals, operational needs, and management information.
- Document analysis examines procedures, reports, and screens to reveal responsibilities, information flows, and business rules.
- Visualisation and modelling use diagrams to clarify problems, processes, data relationships, and interactions with a solution.
- Critical success factor analysis connects reporting and information needs to organisational measures of success.
- Scenario analysis and storytelling examine transactions and experiences, revealing exceptions and alternative outcomes.
- Prototypes and wireframes make possibilities visible and help stakeholders clarify, correct, or extend requirements.

### Making tacit knowledge explicit

Explicit knowledge can be described directly. Tacit knowledge is embedded in skills, habits, assumptions, and intuition. Experienced staff may perform actions automatically, omit apparently obvious information, or use terminology that outsiders interpret differently.

Observation and shadowing reveal work as it occurs. Protocol analysis asks a person to perform a task step by step while explaining each action. Repetition can uncover steps omitted from an initial account. Decision tables can help clarify intuitive judgements and the conditions influencing them.

Conceptual models, scenarios, and prototypes help stakeholders imagine unfamiliar processes. Cultural or language differences may require extended investigation rather than assumptions about shared understanding.

Organisations also hold collective tacit knowledge through norms, informal networks, and stories about earlier successes and failures. Changes that conflict with established practices can encounter resistance. Analysts need to understand these influences, especially in projects spanning departments.

Staff may present an overly favourable account of working practices if analysts are perceived as representatives of management. Trust, interviews, and observation can reveal a fuller account. Knowledge uncovered through observing, recounting, and enactment becomes useful to the project when it is recorded, clarified, and shared.

No single technique reveals every kind of knowledge equally well. Interviews suit information people can readily explain, while shadowing and protocol analysis expose practical skills. Workshops and prototypes help explore unfamiliar possibilities. Technique selection depends on the knowledge gap and working context.

### Recording emerging requirements

Initial discussions produce a mixture of problems, opinions, goals, and proposed features. A preliminary requirements list records these items and their sources without assuming that all will be accepted. Diagrams, user stories, and data models can also capture early understanding.

Analysis begins while elicitation continues. A fresh review by another analyst can expose overlooked questions. Requirements are then developed into forms appropriate to the project, such as catalogue entries, models, or backlog items.

## Analysing and checking requirements

Analysis combines different stakeholder perspectives into a coherent whole. Requirements are grouped by type, business activity, or use case to reveal relationships, omissions, duplication, and conflict. Models provide additional checks on completeness and consistency.

Each requirement needs examination against several questions.

1. Does it contain several needs? Recording, amending, and cancelling a booking are separate capabilities, potentially with different priorities and acceptance criteria.
2. Does it duplicate or overlap another requirement? Duplicates can be merged, while overlaps need clearer boundaries.
3. Does it support an agreed objective and address an underlying need or cause?
4. Is it technically, organisationally, and financially feasible?
5. Does it conflict with another requirement? Negotiation may resolve differences, while unresolved decisions require an authorised business representative.
6. Does it prescribe an implementation before establishing the need?
7. Is its meaning clear enough for development, validation, and testing?

Technical feasibility concerns available technology and its ability to meet expected demand, security, and reliability needs. Business feasibility concerns strategy, culture, and organisational acceptance. Financial feasibility compares costs, benefits, and available funding.

A request to print expected deliveries illustrates premature solution selection. The underlying need may be to alert staff about deliveries due within a specified period. Printing is one possible response. Similarly, inaccurate stock levels identify a problem whose cause may involve people or processes as well as software.

An apparently precise requirement can still conceal important questions. Automatic recalculation of reorder quantities requires defined variables, calculation rules, and triggers. A separate facility for staff to adjust those quantities may complement or conflict with automation. Analysis establishes the intended relationship before either requirement is accepted.

Good requirements are clear, concise, consistent, relevant, unambiguous, correct, testable, and traceable. A shared glossary reduces misunderstandings across business areas. Supporting models can hold detailed conditions and data definitions without obscuring the main requirement.

Acceptance criteria establish how achievement will be assessed, including relevant non-functional conditions. Source information and links to business objectives preserve traceability.

For user stories and backlog items, INVEST provides a related quality check: independent, negotiable, valuable, estimatable, small, and testable. Items should describe useful outcomes, support collaborative clarification, and be small enough for the intended iteration.

Independence supports treating an item as a distinct need. Negotiability leaves room to clarify how the outcome will be achieved. Estimability requires enough understanding to assess size or effort. Testability requires specific measures, rather than an assumption that completion will be self-evident.

Analysis may lead to acceptance, rewording, merging, separation, or further investigation. The required level of detail varies, but readiness always requires sufficient clarity and coherence for the next activity.

## Priorities and incremental delivery

Prioritisation directs limited resources towards the most important needs. Categories such as high, medium, and low require shared definitions. MoSCoW distinguishes four delivery priorities.

| Priority | Meaning |
| --- | --- |
| Must have | Essential to the current increment, which would be unacceptable without it. |
| Should have | Essential to the solution but capable of short-term deferral. |
| Could have | Desirable, but the solution remains acceptable without it. |
| Want to have, but will not have this time | Deferred for later consideration, potentially because of future business needs or effects on other commitments. |

Slicing divides requirements work into manageable subsets. High-priority requirements receive sufficient detail for development, while others remain at outline level until needed. Each subset still requires elicitation, analysis, validation, documentation, and appropriate traceability.

Complex requirements can also be divided by scenario. A common transaction path may be delivered first, with rare exceptions deferred or handled manually where circumstances permit. These choices depend on business priorities and delivery constraints. Separate slices must remain consistent with the whole solution.

## Business rules

Business rules govern permitted actions and operational decisions. They may be difficult to uncover when embedded in software, taken for granted, or understood intuitively.

Constraints specify what may or may not happen, such as age restrictions or limits on simultaneous rentals. Precise statements, data models, and definitions help describe them.

Data constraints can also be represented through matrices identifying how information is created, read, updated, and deleted.

Operational guidance determines how transactions, decisions, and calculations proceed. Examples include identity checks, complaint handling, and commission calculations. Process models and decision tables clarify decision conditions. Formulae, structured English, and pseudocode express calculations.

The appropriate representation depends on the rule's complexity. Clear rules connect business policy to the behaviour required from processes and systems, supporting consistent decisions and testable outcomes.

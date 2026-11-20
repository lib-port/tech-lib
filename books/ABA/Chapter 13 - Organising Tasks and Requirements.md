# Chapter 13: Organising Tasks and Requirements

Business change requires a clear understanding of the problem or opportunity, the intended benefits, and the constraints on possible solutions. Without that context, detailed requirements can become fragmented or inconsistent. Solutions may combine software, processes, staff skills, and organisational changes. Some need no new software.

Business analysts work with stakeholders to establish these needs, assess proposed requirements, and prioritise delivery. Analysis examines purpose, cost, feasibility, and urgency, including whether a request addresses an underlying problem or its symptoms. Documentation needs enough detail to support decisions and delivery, with further detail developed when useful. Requirements management keeps later work visible while allowing priorities and scope to change.

## Four types of requirement

| Type | Purpose and examples |
| --- | --- |
| General | Establishes business goals and obligations, including legislation, organisational policies, branding, and proposed services. Broad requirements may need to be divided into more specific requirements. |
| Technical | Defines constraints such as approved hardware, software, networks, and data standards. Existing definitions can often be reused. |
| Functional | Describes the capabilities and goals the solution must support. Use cases, user stories, and catalogue entries can record these requirements. |
| Non-functional | Defines service quality, including security, capacity, scalability, availability, robustness, maintainability, continuity, backup, recovery, response times, deletion, archiving, compatibility, accessibility, and usability. |

General requirements warrant early scrutiny because they guide where effort is invested and when. Reusable policies and standards still need to be considered in the project's context.

Non-functional requirements can apply to one function or across a solution. A time limit for taking a restaurant order sets a quality condition for one activity. Rules controlling access to information may affect many activities. Quality requirements can concern software, manual work, or both.

## Requirements catalogues

A requirements catalogue provides a central record, usually grouping related requirements. Entries may identify the requirement, its description, type, owner, source, priority, rationale, related documents, and version history. The owner is responsible for decisions about the requirement, while the source identifies where it originated. Contractual commitments may make this structured record especially useful.

A catalogue need not contain exhaustive detail before it can be agreed. Broad policies can apply wherever relevant without repeated cross-references. A requirement to record customer details can refer to a data model for its precise meaning. Duplicating descriptions across catalogues and models wastes effort and risks contradictions. Detail should reflect the requirement's priority and the decisions currently needed.

## Backlogs and delivery

A backlog organises work to be undertaken. A solution backlog extends beyond software to include the people, processes, and organisational changes needed for business improvement. For example, a work item might concern common instructions for expense claims rather than a software feature.

| Backlog | Scope |
| --- | --- |
| Solution | The evolving, prioritised master list of work items for the overall solution. |
| Release | A coherent set of changes that can enter operation together and provide value. A release may span several iterations. |
| Iteration | Items selected for analysis, development, and testing during one development cycle, producing potentially deployable functionality. |

The solution backlog develops as understanding improves. Investigating items can reveal further requirements or divide large items into smaller ones. The project team and business stakeholders refine priorities together, keeping decisions aligned with business goals. This continuing process is known as backlog refinement. The backlog remains open to revision as further details emerge. Analysts can prepare upcoming work while the delivery team concentrates on its current iteration.

A release needs sufficient completeness to avoid substantial operational workarounds. Iteration planning also needs contingency because estimates can be wrong. A mix of 'must have', 'should have', and 'could have' items allows lower-priority work to be deferred when delays emerge, while mandatory work receives priority.

## Using catalogues and backlogs together

Catalogues and backlogs serve complementary purposes. A catalogue can retain business requirements, technical constraints, and quality requirements that apply throughout the solution. A backlog organises deliverable work and drives release and iteration planning.

During early investigation, a catalogue can record business needs and constraints before a solution's necessity or feasibility is established. A delivery backlog may be premature at that stage. Later, the catalogue provides common definitions for requirements that affect software, processes, and people. This keeps enduring constraints visible without repeating them in every work item.

## Recording service quality

Non-functional requirements need deliberate analysis because their scope and complexity vary, and they are easily overlooked until late in a project. Requirements for data deletion may derive from policy or legislation, while availability requirements may apply across a system.

A quality requirement associated with one feature can appear in its user story or acceptance criteria. For example, ticket availability information might need to appear within five seconds. The story provides a basis for further discussion, rather than a complete specification.

Solution-wide requirements generally suit a catalogue. An access matrix can map user roles to permitted information and functions. Visible reminders, such as notes displayed during an iteration, can keep important constraints in view while the catalogue holds the detail. Complex rules may need a separate description even when they concern only one feature.

## Connecting business goals with detailed work

General requirements establish the goals and obligations from which functional and non-functional requirements develop. Technical requirements constrain how both can be delivered. These relationships help prevent local preferences from displacing wider organisational needs or obscuring effects on cost and timing. Examining a requirement's rationale also tests its connection with organisational strategy and critical success factors. A customer support policy, for example, may generate accessibility requirements, while a new service may require registration and delivery functions.

Business use cases connect user roles, triggering events, business processes, and goals. They can be broken into system use cases describing software functions, with manual work and external services included where relevant. Their focus on functions makes them less suitable for documenting broad policies, technical constraints, or many quality requirements.

User stories describe desired functionality from a user's perspective. Stories selected for delivery need to fit within an iteration. Larger stories, called epics, need to be split into smaller stories before reliable estimation and delivery. Some stories may be fulfilled through manual processes supported by software, reinforcing the need to consider the whole business activity. Stories initiate analysis and design rather than supply every implementation detail.

Isolated stories can obscure the overall solution. A hierarchy of business and system use cases can provide context for stories. Alternatively, a context diagram can establish user roles before their stories are developed. Prioritised, estimated stories then support iteration planning.

Further analysis may uncover unspoken working knowledge, data needs, business rules, and interactions. Associated models retain this detail without overloading the backlog. Selecting suitable recording techniques preserves the connection between business purpose and delivery while avoiding unnecessary documentation.

# Chapter 12: Modelling Stories and Scenarios

Agile requirements development connects business goals with useful working software. User stories identify small outcomes that users need. Scenarios clarify how those outcomes occur, behaviour-driven development defines testable examples, and story mapping connects individual stories to the wider process.

Requirements gain detail through collaboration as development approaches. Excessive early specification can become outdated and create unnecessary maintenance work. Business analysts help customers and developers identify roles, divide goals, and document enough information to support decisions. Different requirements need different formats, particularly when general, technical, or non-functional requirements cannot be expressed effectively as user stories.

## User stories and business value

A user story identifies a user role, a desired capability, and its intended benefit. It describes a useful outcome small enough to deliver within an iteration, a development cycle typically lasting two to four weeks. Use cases provide broader context by describing interactions and goals that may span several iterations.

A story begins a conversation. Its brief wording does not constitute a complete specification or a contractual commitment. Detail emerges through discussion, supported where necessary by models, business rules, designs, and prototypes.

| Term | Meaning |
| --- | --- |
| Theme | A heading that groups related stories, such as course bookings or payments. |
| Epic | A large story that needs division into smaller goals before development. |
| User story | A valuable user outcome that can be completed within an iteration. |

Themes organise work, while epics represent work awaiting decomposition. The term epic can also describe a major business or portfolio initiative, so its intended scope needs clarification.

Once an epic has been divided, its smaller stories describe the work. A theme can retain the logical grouping without preserving the epic as a separate requirement.

The INVEST criteria describe useful story qualities.

| Criterion | Requirement |
| --- | --- |
| Independent | Provides value without depending on other stories. |
| Negotiable | Allows discussion of detail and implementation. |
| Valuable | Delivers an outcome that a user or customer values. |
| Estimatable | Contains enough understanding for the team to estimate the work. |
| Small | Fits within an iteration. |
| Testable | Has acceptance criteria that can establish completion. |

## Dividing large stories

Decomposition preserves useful user goals. Dividing an epic into technical components can leave an iteration without a complete outcome to demonstrate. Logging in and entering payment details, for example, are steps towards booking a course rather than independently valuable booking outcomes.

A compound story contains several goals. Booking a flight might include booking one seat, booking several passengers, reserving extra legroom, and ordering a meal. These can receive different priorities. Other divisions follow business rules, data sets, payment methods, or actions such as creating, viewing, changing, and cancelling bookings.

A complex story contains uncertainty that prevents estimation. A spike is a time-limited investigation of business rules or technical options. Its findings support later estimation and decomposition. If uncertainty remains, the team reassesses whether further investigation is justified. The investigation produces knowledge, while subsequent stories deliver user outcomes.

## Card, conversation, and confirmation

The three Cs connect a story's brief description with shared understanding and evidence of completion.

- Card: a short description records the role, capability, and benefit. It serves as a planning reminder and may include priority and estimated effort.
- Conversation: customers, developers, and other participants clarify needs and negotiate detail over time. Workshops help identify priority roles and divide broad goals into useful stories.
- Confirmation: agreed acceptance criteria establish whether the delivered functionality achieves the story's goal.

Each story needs one user perspective and a meaningful endpoint. Managing bookings is too broad to establish completion, while viewing, updating, and cancelling a booking provide clearer outcomes. A facilitator helps workshop participants contribute and reach shared decisions.

Workshops can begin with two or three priority roles and their broad goals. Business analysts often facilitate discussion among developers, the product owner, customers, and end users.

Acceptance criteria can expose business rules and constraints before development. The SPAM prompt covers security, performance, availability, and monitoring or measurement. For course joining instructions, confirmations might specify dispatch deadlines, the correct recipients, daily capacity, and dispatch records.

A story selected for an iteration requires formal acceptance tests and is complete only when those tests pass. Further tests may emerge as the team uncovers story details. Automated tests support repeated checks as the software changes. Formalising tests differs from treating the original story wording as a fixed contract.

Organisational approval practices also influence suitability. Requiring contractual sign-off of every story conflicts with the collaborative flexibility that user stories are intended to support.

## Scenarios

A scenario describes activities triggered by an event and leading to an outcome. Events can originate outside a system, arise internally, or occur at a specified time. Scenarios reveal interactions, activity sequences, and the checks needed to establish correct behaviour.

Scenario development begins with the triggering event and relevant interactions, then establishes the sequence and alternative paths. This exposes assumptions, missing data, and misunderstood business rules. Exceptional conditions, such as 200 invoices raised concurrently, can reveal performance requirements and corresponding tests.

A use case can contain a main flow and several alternatives, with each path forming a scenario. A usage scenario explores one specific actor and situation, often when that detail becomes necessary. A behaviour-driven development scenario expresses acceptance criteria for a small story through a concrete example.

## Behaviour-driven development

Behaviour-driven development (BDD) brings business, development, and testing perspectives together. Collaborative examples reduce misunderstandings that can arise when specifications pass separately between analysts, developers, and testers. They also connect development work to business objectives.

These perspectives need representation in discussion, but they do not necessarily require three separate job roles.

BDD combines examples written in shared language with automated tests based on those examples. Gherkin expresses a scenario through Given, When, and Then: the starting conditions, the action, and the expected result. A feature can have several scenarios covering different circumstances.

| Element | Course booking example |
| --- | --- |
| Given | A registered customer has selected a scheduled course with more than one place available. |
| When | The customer books one place. |
| Then | The booking is confirmed, and the available places decrease by one. |

## Story mapping

A story map shows how individual stories contribute to an overall process. It restores context that a flat backlog can obscure and displays workflow, dependencies, and proposed releases. The technique also applies to business process improvement.

Story mapping develops through six stages.

1. Scope and roles: preliminary analysis identifies users, broad goals, and existing business processes.
2. Logical groupings: related stories form themes, such as managing bookings or payments.
3. Narrative flow: themes run from left to right in the order of work, forming a backbone. Relevant epics or tasks sit beneath them.
4. Workflow checks: comparison with business processes exposes gaps, particularly where responsibility passes between roles.
5. Decomposition: smaller stories sit beneath relevant tasks. A story that does not fit may reveal missing work or exceed the agreed scope.
6. Release planning: horizontal boundaries separate the stories selected for each deliverable from later work.

Stories can be arranged vertically by frequency of use to support prioritisation. The 'Good, Better, Best' approach distinguishes basic functionality, improvements, and more ambitious possibilities. These categories help teams explore alternatives before committing to development.

## Learning and releases

An early minimum viable product or minimal viable solution may be an experimental prototype that tests assumptions or reduces risk. It may use no real data and be unsuitable for operational use. Feedback generates learning and further stories.

A later minimum marketable product needs sufficient functionality for business use, addressing priority needs and expectations about the user experience. Each deliverable requires a coherent minimum set of stories appropriate to its purpose. The 'Good, Better, Best' approach can support that choice alongside business priorities. A release may contain several iterations.

Early demonstrations help teams revise unsuitable ideas before substantial investment. Restricting releases to useful functionality also limits interface clutter, usability problems, and unnecessary maintenance costs.

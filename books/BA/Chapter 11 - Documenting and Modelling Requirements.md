# Chapter 11: Documenting and Modelling Requirements

Requirements define what a business solution needs to provide. Clear documentation helps stakeholders agree on those needs, supports development and testing, and preserves the reasoning behind decisions. Acceptance criteria establish whether the required outcomes have been delivered. After implementation, requirements records support maintenance and the assessment of business benefits.

Text and models provide complementary views. Text describes individual needs and their context. Models clarify scope, behaviour, data, and relationships. Each model represents a particular perspective, so constructing and comparing models can expose omissions, contradictions, and unanswered questions.

## Choosing the documentation approach

The appropriate format and level of detail depend on the development approach, requirement type, and project circumstances. Requirements catalogues, user stories, business process models, use case models, and data models serve different purposes and can be combined.

Linear approaches generally establish an agreed requirements baseline before design, development, or purchase. Requirements are reviewed and maintained as changes occur. Agile approaches outline needs early and refine them through discussion and successive iterations. Even an outline needs sufficient clarity to support prioritisation, planning, and development.

Progressive elaboration can reduce the effort spent specifying features that later change. However, attention to individual features can obscure business objectives, encourage uncontrolled scope growth, and weaken traceability. Documentation needs to preserve the wider context and remain useful for subsequent maintenance.

Detail should reflect the analysis stage, delivery method, and priority. A deferred requirement rarely needs immediate specification. Bespoke development may require fuller definitions than an evaluation of packaged software. Premature precision can introduce assumptions that later require correction.

## Requirements catalogues

A requirements catalogue organises individual requirements and records their business context. Its fields are selected according to need rather than completed automatically.

| Information | Purpose |
| --- | --- |
| Identifier, name, and description | Establish a unique reference and explain what is required. |
| Source, owner, and author | Distinguish the information source, authorised business decision-maker, and documenting analyst. |
| Type, priority, business area, and stakeholders | Classify the requirement and identify its importance and interested parties. |
| Rationale and acceptance criteria | Explain the business justification and conditions for acceptance. |
| Related requirements and documents | Preserve dependencies, constraints, and supporting evidence. |
| Comments, resolution, and version history | Record questions, decisions, changes, and their reasons. |

Descriptions can identify an actor or system, an action, and an object. For example, a receptionist shall be able to view a customer's name, address, and telephone number. Using 'shall' can distinguish required behaviour from priority labels such as 'must' or 'should'.

Functional requirements may be linked to non-functional constraints, including security, usability, and response times. Acceptance criteria need enough precision for business representatives to determine whether delivery satisfies the requirement.

The source supplies information, while the owner has authority to approve the requirement. Recording these roles separately helps resolve questions and preserves accountability when priorities or interpretations change.

An initial record may contain only an identifier, name, description, source, and author. Analysis adds ownership, priority, relationships, and supporting references as needed. Resolution records whether a requirement is implemented, deferred, merged, or dropped. Version history preserves subsequent changes.

Requirements distinguish business needs from implementation choices. A request for a customer database names a possible solution. Specifying the information and capabilities needed describes the underlying requirement. Modelling, prototyping, and further discussion can establish details that stakeholders cannot yet define.

## User stories

A user story briefly identifies a role, the capability required, and its purpose. For example, a registered customer needs to view previous orders to track delivery. Stories are particularly useful for functional requirements and collaborative development. They provide a starting point for discussion rather than a complete specification.

The three Cs describe their development:

- Card: a concise record captures the essential need.
- Conversation: discussion explores details and develops shared understanding.
- Confirmation: acceptance criteria establish whether the goal has been achieved.

A product backlog holds stories, usually in priority order, for selection into iterations. Story points estimate relative effort by comparing the size and complexity of work with other stories, including completed work.

Acceptance criteria make broad goals testable. For order viewing, they might restrict access to registered customers, limit each customer's view to their own orders, and specify the delivery information displayed.

Large or compound stories, often called epics, can be divided into smaller stories for prioritisation and development. Some epics represent business goals requiring changes to people, organisation, processes, and technology. Non-functional requirements, particularly security constraints, may need more precise definitions than the story format provides.

## Use cases and functional scope

Use case models connect external actors with the capabilities they need. A context diagram first treats the solution as a single unit, showing its business environment and major interactions. Actors may be people, organisations, or external systems.

Business use cases describe capabilities across the business solution, including manual work and activities partly supported by software. System use cases identify the functions provided by a software system. Recording a customer, for example, can involve accepting, validating, and storing customer details.

In Unified Modeling Language (UML), actors appear outside a system boundary, while use cases appear as named ovals inside it. Association lines connect actors to the functions they use. Use case names usually combine a verb and noun, such as 'Register customer'. The boundary helps establish what falls within the system's scope.

An outline use case description records the actor, name and identifier, goal, main actions, and exceptions. A detailed description also identifies the triggering event, preconditions, postconditions, main success sequence, alternative flows, priority, and expected frequency or volume. Relevant security and performance requirements can be attached.

Preconditions describe what must already be true before an interaction begins. Postconditions describe the resulting state. For registration, an administrator may need to be logged in and authorised, while successful completion leaves a new customer registered. A time event can also trigger system behaviour.

Alternative flows describe different outcomes or conditions. Customer registration might encounter an existing record, missing contact details, or incorrect information. These paths need clear links to the main sequence. Activity diagrams can clarify processing, while decision tables can express combinations of conditions and actions.

Shared behaviour can be defined once through an `<<include>>` relationship. Several order functions might include identity confirmation. The arrow points towards the included use case. An `<<extend>>` relationship connects additional behaviour, such as accepting an order for unavailable stock, to the use case it extends. Its arrow points towards the original use case. An extension may be delivered later if its priority permits.

Use case diagrams describe capabilities and participation. They do not show processing order. Models also require sound information and consistent interpretation of notation. Collaborative development and familiar business terminology help stakeholders identify errors.

## Entity relationship models

Data models define the information a solution must hold and the rules connecting it. They support business analysis, database design, and evaluation of packaged software.

An entity is a category about which information is required, such as Customer, Order, or Booking. An entity occurrence is a particular instance. Attributes describe its data, such as an order number or placement date. A key is an attribute, or combination of attributes, that uniquely identifies an occurrence. Detailed definitions can be held in a data dictionary to keep diagrams readable.

In a relational database, entity types typically correspond to tables, occurrences to records, and attributes to fields. Interviews, existing reports, observations, and information needs help establish these definitions.

Relationships express business connections. Cardinality identifies whether they are one to one, one to many, or many to many. Optionality establishes whether participation is required. Both directions need analysis. A customer may exist without an order, while every order must belong to a customer. A different business rule could require every customer to have placed at least one order.

Fully mandatory relationships require participation on both sides, as when every order contains an order line and every line belongs to an order. Fully optional relationships permit independent existence, as when calls need not produce orders and orders need not originate from calls.

Many-to-many relationships are usually resolved through a link entity. Assignment connects employees and projects, with each assignment belonging to one employee and one project. It can also hold assignment dates or duration. Similarly, Order line connects orders and products. This exposes information that the original relationship might conceal.

Resolving the relationship also supports database implementation, since most database management systems do not directly support the original many-to-many structure. Each new connection becomes one to many.

Relationship names clarify meaning in both directions. Exclusive relationships permit one alternative while excluding others, such as an employee assigned to either an office or a sales region.

Notation varies. Ellis-Barker notation uses rounded entity boxes, crow's feet for many, and solid or dotted line sections for mandatory or optional participation. Other conventions use bars and circles. The underlying business rules require the same precision.

## Class models

A UML class model describes categories of objects, their attributes, operations, and associations. A class provides a shared definition, while an object is an individual instance with its own values. Order is a class, and a particular customer's order is an object.

A class rectangle commonly has sections for its name, attributes, and operations. Operations describe available behaviour, such as updating an order's fulfilment date. A method defines the processing that implements an operation. Encapsulation allows other objects to request operations without depending on the internal data structure.

Associations connect classes. Multiplicity states the permitted minimum and maximum number of related instances.

| Multiplicity | Meaning |
| --- | --- |
| `1` or `1..1` | Exactly one |
| `0..1` | Zero or one |
| `*` or `0..*` | Zero or more |
| `1..*` | One or more |
| `1..20` | Between one and twenty |

These values express business rules. Requiring one or more orders per customer differs from allowing a customer with none. A specified upper limit can express a restriction such as a maximum number of project allocations.

Class models permit many-to-many associations. A manager may oversee several projects, and a project may have several managers over time. Optional participation allows newly appointed managers without projects and projects awaiting assignment. The intended time perspective needs to be clear.

An association class holds information about a relationship. Assignment might record a project manager's start and finish dates on a project. If the same manager can leave and later return, separate assignment periods require Assignment to become an independent class capable of recording repeated pairings.

Generalisation places common features in a broader class. Subclasses inherit those features and add specialised details. OfficeEmployee and SalesPerson might inherit identification and employment details from Employee while retaining different attributes and associations. Some associations apply to all employees, while others apply only to a subclass.

## Checking consistency

Use case, process, and data models describe different views of the same solution and need to align. Cross-checking can reveal functions without supporting data, process tasks without software support, or information that is recorded but never used.

A CRUD matrix compares functions, events, or processes with entities or classes. Each entry identifies whether the activity creates, reads, updates, or deletes the data. Missing operations prompt investigation. A customer record might lack an update function, or a Complaint class might have no supporting processes.

These gaps are questions rather than automatic proof of error. They may indicate missing requirements, incorrect models, unnecessary data, or activities outside the agreed scope. Investigation can also reveal reporting needs and changes that must remain consistent across related records.

## Maintaining useful documentation

Agile values working software more highly than comprehensive documentation, while retaining a role for useful records. Initial documentation can combine general and technical requirements, context and use case diagrams, a story backlog, non-functional constraints, and a data model. Shared constraints can be defined once and applied across development.

Documentation also supports later enhancements, defect correction, and changing business needs. Code inspection and process observation can reveal how a solution works without explaining why it was designed that way. Requirements preserve motivations and priorities, while models preserve scope and business rules. Records need to be updated, or created where absent, to reflect the operational solution.

Documentation sufficient for an initial development iteration may be inadequate for later maintenance. Function, process, and data models can provide the broader view needed to assess proposed changes and understand their effects across the solution.

A business requirements document (BRD) can bring relevant material together. Its usual components are:

- Business background, objectives, and scope.
- Proposed process models, with existing processes where useful.
- Context and use case diagrams.
- A data model.
- A requirements catalogue or user story backlog.
- A glossary of agreed business terms.

A glossary preserves precise business terminology while making it accessible to analysts and reviewers unfamiliar with a particular area. An existing organisational glossary can supply definitions for a project-specific version.

Assumptions and decisions can be included when useful. The structure and depth depend on the project's needs. A coherent set of records gives stakeholders a shared basis for validating requirements, assessing change, and maintaining the solution.

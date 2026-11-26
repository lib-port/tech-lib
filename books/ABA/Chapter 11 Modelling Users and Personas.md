# Chapter 11: Modelling Users and Personas

Effective business change depends on understanding the people who use a service, the work they perform, and the goals they pursue. In agile projects, user modelling connects these needs with business objectives and system requirements. Roles, personas, use cases, and user journeys provide complementary views of the proposed solution.

## The value of modelling

Models simplify complex situations so stakeholders can explore scope, compare options, identify gaps, and test assumptions. Creating them collaboratively helps participants exchange knowledge and establish shared understanding. Workshop discussion can be as valuable as the finished model.

Different models connect the business system, the proposed solution, and its detailed components. This connection helps teams assess individual features within the wider purpose of a change. The same techniques also support business improvements that do not require an IT component.

Modelling follows the agile principle of 'just enough, just in time'. Teams develop sufficient detail for the decision at hand and update models when they remain useful. Excessive refinement produces diminishing returns. Working software remains the priority, with documentation supporting its delivery.

Usage concerns who interacts with a system and why. Functionality concerns what the system does in response. Both contribute to functional requirements, which must be balanced with non-functional requirements governing qualities such as usability, accessibility, performance, and security. These requirements can also constrain which functions are feasible.

## Understanding users and roles

Job titles offer a starting point for user analysis, but tasks and circumstances reveal more. Relevant factors include:

- Motivation, attitudes, and reasons for using the system.
- Literacy, numeracy, technical skills, and specialist knowledge.
- Task frequency and whether system use is compulsory or optional.
- Collaboration, time constraints, and competing demands on attention.
- Safety and security risks associated with the work.

The depth of analysis depends on the complexity of the change and the diversity of the user community. User experience analysis also considers people's emotions, behaviour, and surroundings during an interaction.

A user analysis matrix can map job titles against tasks or compare frequency of use with whether use is compulsory. It can support analysis before the extent of automation has been decided.

A user role groups people who need similar functions, responsibilities, and access rights. Roles are defined by the work performed rather than job titles alone. Each role provides a perspective for user stories and may appear as an actor in a use case diagram.

Workshops help customers and developers identify, discuss, consolidate, and describe roles. Brainwriting allows participants to record and share ideas silently, often over 10-15 minutes, before discussion begins. This gives quieter participants more opportunity to contribute. Roles that would generate the same user stories can then be combined. Short role cards record their tasks and distinguishing features.

## Personas and misuse characters

Roles describe shared responsibilities, while personas explore differences among the people performing them.

| Profile | Focus |
| --- | --- |
| User role | Shared tasks, required functions, responsibilities, and access rights. |
| Persona | Characteristic goals, motivations, skills, attitudes, and circumstances within a role. |
| Misuse character | Behaviour that could harm the system or business through error or deliberate misuse. |

Personas are fictional profiles grounded in research. Names and personal details help teams imagine users' circumstances and understand their priorities. Several personas may be needed for one role, particularly where users have different constraints or preferences.

For example, an independent consultant who pays for training and loses income while attending may prefer short or weekend courses. That preference can inform service design and priorities. Personas also support usability and accessibility decisions. Their strategic importance can change as the customer population changes.

Misuse characters examine harmful behaviour, including abuse by people with legitimate access. These fictional, sometimes exaggerated profiles can expose security, performance, and information protection requirements. Recording the behaviour and associated risk helps teams consider safeguards alongside normal use.

## System context and scope

Understanding users' goals and interactions connects project scope with business objectives. An agreed context supports priority decisions while allowing scope to evolve.

A context diagram shows the system boundary and the external people or systems that interact with it. Internal functionality is omitted so participants can concentrate on interfaces and responsibilities. Selected interactions may be labelled, but excessive detail can obscure the overall view.

Stakeholders develop this initial view together. A use case diagram then expands it by showing the services actors require within the system boundary.

## Use cases and incremental delivery

A use case describes how an actor interacts with a system to achieve a goal. It can begin as a named goal and acquire detail as complexity, priority, and development needs require. Extensive specification is unnecessary for every use case.

Three useful levels are:

- Discovered: the actor and goal have been identified.
- Briefly described: a short explanation establishes the intended service.
- Fully described: the description includes triggers, preconditions, outcomes, interaction sequences, alternative paths, and relevant quality constraints.

Intermediate outlines can support gradual refinement. A brief description may provide enough context when user stories carry the implementation detail. More complex cases may need fuller analysis, particularly when teams must decide which paths to automate and which to handle manually.

Use cases and user stories can complement each other. The use case preserves the overall goal and its possible paths, while stories describe smaller requirements. Use case slices allow teams to prioritise and deliver parts of a larger interaction across releases.

The basic flow records the successful sequence, sometimes called the 'happy path'. For a course booking, a customer selects a course and date, supplies payment details, and receives confirmation. Alternative flows address unavailable dates, unsuitable options, invalid payment details, or a decision to book by telephone. Some alternatives achieve the goal through another route, while others end the interaction.

Applying 'what if' analysis to each step reveals exceptions and required responses. Activity diagrams can clarify branching paths. Detailed descriptions also capture business rules and requirements such as response times, access restrictions, and concurrent usage.

## User journeys

A user journey traces a role or persona pursuing a goal across manual processes, systems, and interfaces. It records the steps, their sequence, and the emotions or difficulties experienced along the way.

A current, or 'as is', journey reveals gaps and pain points. A proposed, or 'to be', journey explores a future experience and its potential benefits.

For example, a course registrar may receive an emailed booking, update a spreadsheet, create a confirmation, and send it to the customer. Mapping this sequence can expose restricted access to booking information, slow manual updates, and opportunities for input errors.

The format can be a sketch or a structured diagram. Its value lies in making the user's experience clear. Combined with roles, personas, and use cases, journeys help teams connect business goals, system behaviour, and practical experience without developing more detail than the work requires.

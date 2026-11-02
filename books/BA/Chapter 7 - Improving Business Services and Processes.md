# Chapter 7: Improving Business Services and Processes
# Improving business services and processes

Business processes are the means by which an organisation carries out its work and delivers its products and services to customers. Value streams, the sequences of activities that create value for customers, sit at the top of a hierarchy of process models that runs from the whole enterprise down to the steps one person performs. Improvement at every level relies on standard modelling notations, structured improvement methods, and performance measures.

## The business process hierarchy

The hierarchy comprises three levels, each usually modelled with the Unified Modeling Language (UML) or Business Process Model and Notation (BPMN).

| Level | What it represents | Typical modelling technique |
| --- | --- | --- |
| Enterprise | The value stream of high-level activities that delivers a product or service and fulfils the value proposition | Value stream or value chain diagrams |
| Event-response | The process that responds to a business event, made up of tasks performed by designated actors | UML activity diagrams or BPMN |
| Actor-task | The steps performed by one actor, in one place and at one time, in response to a task-initiating event | Text descriptions or UML activity diagrams |

Every level has an input, a process that responds to the input, and an output. Analysts usually work from the top down, expanding each level into the one below. The work is iterative, because detail uncovered at the lower levels often requires changes to the higher-level models.

## Why organisations model processes

Process models clarify the core activities needed to deliver products and services. They show how a process is carried out, which actors and tasks form it, and how each task relates to a process and each process to a value stream. These connections give managers a holistic view and show staff how their work relates to that of others.

Standard models embed consistency, so customers receive the same level of service whoever they contact. A model of a current process is known as an 'as is' model, and a model of an improved one as a 'to be' model. A documented hierarchy also demonstrates compliance with legal regulations and with the criteria used to evaluate enterprise performance.

## The enterprise level

The traditional view of an enterprise is the organisation chart, which shows functions such as production, finance, sales and marketing, and customer service. It focuses on internal reporting lines, omits collaboration across business areas, shows no links to the outside world, and is static. The value stream view contrasts with this picture. It is often cross-functional and focuses on the customer experience. Staff who see only their own area may lose sight of the whole process and the customer's viewpoint, so business analysis is best conducted with several views.

### Value streams, SIPOC, and value chains

An enterprise level model shows the core areas of process that together deliver a product or service. The supplier, input, process, output, customer (SIPOC) framework extends the model so that all five elements are examined. For a sales organisation, suppliers provide the products, the processes record the order, take payment, and deliver the goods, and consumers receive them.

Michael Porter's value chain offers an alternative framework. Primary activities deliver the value proposition directly: inbound logistics, operations, outbound logistics, marketing and sales, and service. Support activities, namely firm infrastructure, human resource management, technology development, and procurement, enable the primary ones. The model was shaped by manufacturing, and service organisations usually need to combine operations and outbound logistics.

### Value propositions

A value proposition states the beneficial outcomes that an organisation believes its products or services offer, shows that they meet what customers desire or need, and differentiates the organisation from its competitors. Low-cost airlines, for example, focus on safety, cost, and efficiency rather than pretending to compete with full-service carriers. Kaplan and Norton, the architects of the balanced scorecard, identified three elements of successful propositions: product or service attributes (functionality, price, quality, choice, and availability or timing), customer relationship, and image. Osterwalder and Pigneur frame the proposition as pain relievers, which ease the problems customers experience, and gain creators, which help them achieve what they seek. Value is judged by the recipient, so a proposition that promises undeliverable benefits loses business.

### Customers and the external environment

An organisation also operates within an external environment, which Harmon's organisation model adds to the SIPOC elements. Suppliers provide materials, products, finance, services, and staff. Competitors include rivals for customers, rivals for resources, new entrants, and substitutes. Regulation, economic conditions, and environmental sustainability form the wider context.

Customers fall into four categories: consumers who receive the product or service, owners such as shareholders or senior executives, partner organisations, and resellers who sell on the products. Internal customers, such as employees who use support services, must also be considered. Different customer groups hold different expectations, and these often conflict, as when customers want low prices and shareholders want high dividends.

## The event-response level

### Business events and key terms

Each enterprise level activity is executed by business processes, which may cross several functions or departments. Each process is triggered by a business event, which occurs outside the process, and delivers the required outcome in response. Events are of three kinds.

External events, such as an order placed, come from customers or suppliers. Internal events, such as a product change, come from senior staff. Time-based events, such as the end of the month, start a process at a fixed point.

Because modelling terms are not standardised, consistent conventions are needed. A 'process' is a set of tasks, performed by different actors, that starts with a triggering event and ends with an outcome. A 'task' is an individual activity carried out by one actor in one place at one time, a convention called OPOPOT (one person, one place, one time). A 'step' is an action within a task, and business rules at each step determine how work proceeds.

### UML activity diagrams

A UML activity diagram uses a small notation set:

- A filled circle for the event that triggers the process.
- A round-cornered box for a task, which is named with an imperative verb and a noun in business language, so 'pay invoice' is preferred to 'handle payment'.
- A horizontal swimlane for the tasks of each actor.
- A diamond for a decision point, with each outgoing flow labelled by a guard condition in square brackets, such as [product available].
- Paired lines for a fork and join, where work proceeds in parallel.
- A bullseye for the outcome.
- Arrows for process flows, plus an optional timeline.

### BPMN

BPMN is an Object Management Group standard, as is UML. Its notation is precise enough for models to be executed by workflow software. Pools group lanes, the BPMN name for swimlanes, and the actor that initiates the process is shown as a 'black-box pool' with no visible activities. Gateways control the flow, with a plus sign marking parallel paths and the letter O marking points where the flow proceeds along one or more routes. Messages show how processes communicate and collaborate.

That precision can also make a model difficult for business stakeholders to understand. Many specialists therefore advise analysts to use only a limited subset. One example is the 'Level 1' palette described by Silver.

## The actor-task level

The actor-task level examines each task in turn. Analysis covers seven areas: the actor, the triggering event, the input information, the outputs, the costs, the performance measures for accuracy and timeliness, and the steps, with the business rules applied at each. For the task 'check availability of product', the input is the details of the product requested and the output is an order to be fulfilled or a product to be reserved. Calls should last 3 minutes on average and no more than 5 minutes, and the customer's identity must be verified at the start of every call.

## Analysing 'as is' processes

Most processes change incrementally, in an ad hoc and uncontrolled way. Staff usually understand their own part of a process but not the role of others, so a change made to one task may not be communicated across the process. A set of 'as is' models imposes order on this messy situation, highlights where problems lie, and clarifies flows that are often unknown or misunderstood.

Problems tend to fall into two categories. A process lacks customer focus when it ignores customer requirements and expectations, and so fails on accuracy, timeliness, or cost. It lacks organisation focus when it satisfies customers but at significant expense to the organisation, for example through excessive manual work or duplicated tasks.

Hand-offs, the points where one actor passes control of the process to another, are often the root cause of problems. Information can be lost, and queues form when two actors work to different timescales or priorities. A common bottleneck arises when a notification is sent to someone who does not act and does not tell the sender.

Within tasks, analysts look for duplication, redundancy (work once needed but no longer), a lack of standardisation, inefficient practices sustained only by workarounds, and measures that have become less relevant. Even a well-designed process can underperform for other reasons. Staff may lack skills, training, or motivation, resources may be insufficient, the process may be poorly managed, or the assumptions behind business rules may be outdated.

## Improving business processes

Analysis usually reveals several areas for improvement. Some need only a simple fix such as training, while others require revision of the whole process. Six generic strategies can be applied alone, in combination, or within a formal framework such as Six Sigma:

- Simplification removes or combines redundant tasks, which lowers running costs and removes hand-offs.
- Redesign builds into the process the scenarios that staff currently handle through informal workarounds.
- Bottleneck removal corrects a mismatch between the capacity of related tasks, for example where one task produces 50 transactions an hour and the next can absorb only 40.
- Change task sequence reorders tasks or runs them in parallel to improve productivity and timing.
- Redefine boundary extends or reduces the tasks in a process, for example by outsourcing work or letting customers place orders or make bookings online.
- Automate processing applies bespoke software, off-the-shelf products that embody best practice, or workflow systems that route documents through tasks.

### Six Sigma

Six Sigma improves process performance through statistical process control, with the aim of eradicating deficiencies in processes that are critical to customer expectations, such as complaint handling and order fulfilment. It follows five steps known as DMAIC:

1. Define the problem and where its symptoms lie.
2. Measure the data that show the problems and where they occur.
3. Analyse the data to find the root causes.
4. Improve the process by designing, testing, and implementing a solution.
5. Control the solution by monitoring it to prevent recurrence.

The method seeks no more than 3.4 defects per million occurrences. For a distribution company, that would mean delivering the right package to the right place at the right time. Failures would be limited to three or four deliveries in every million.

### Process engineering and Lean

Where no process exists, or where radical change is needed, a new process can be engineered from a blank sheet. The initiating event and the required outcomes provide the basis for the design. Analysts work with business representatives to identify and model options that bridge the route between them.

Lean thinking improves business processes, or any other activity, through principles such as defining value, ensuring flow, and removing or reducing waste. The idea derives from Taiichi Ohno, a Toyota executive who identified 'muda', the Japanese word for waste. The eight 'wastes of Lean' are remembered by the mnemonic TIMWOODS:

| Waste | Description |
| --- | --- |
| Transport | People, materials, or information move unnecessarily |
| Inventory | More materials or unfinished products are held than needed |
| Motion | People make unnecessary movements |
| Waiting | Earlier activities delay the supply of information or resources |
| Overproduction | More is produced than is required at the time |
| Overprocessing | Higher standards are applied than are needed or justified |
| Defects | Mistakes create rework costs and can lose customer goodwill |
| Skills | Capabilities are underused |

## Analysing customer experience

Value is co-created with customers, who hold expectations about the experience of dealing with an organisation as well as about the product itself. An efficient process that supplies accurate information and a quality product may still fail to satisfy, because emotional needs go unmet. The 'voice of the customer' is the term for these expressed needs and expectations.

Two techniques examine the service from the customer's side, because improvement that concentrates on efficiency can damage the customer experience. Both examine 'touchpoints', the instances when a customer and an organisation are in contact. Value network analysis, developed by Verna Allee, maps the roles that deliver a service and the exchanges between them. Roles appear as ovals, solid arrows show tangible exchanges that are paid for, and dotted arrows show intangible exchanges. A red, amber, green (RAG) rating can mark the touchpoints that need improvement.

Customer journey mapping represents every touchpoint a customer encounters. A map is built around a role, such as consumer or reseller, and a persona with a specific goal. The journey is divided into stages and then into touchpoints, each rated with RAG colours, and the map records the customer's emotional responses and opportunities for improvement. Maps should be chronological, should follow one persona from first contact until the need is satisfied, and should place the customer's perceptions rather than internal requirements at the centre.

## Measuring process performance

Process measures monitor performance and show where improvements are required. They should be defined at all three levels of the hierarchy and should cover three areas: financial, such as the cost or income of a process, customer experience, such as satisfaction or net promoter score (NPS), and process efficiency, such as timing and accuracy. They must serve two perspectives, internal management and external customers, and organisations run into trouble when internal measures crowd out customer concerns.

Internal measures are derived from organisational objectives, critical success factors (CSFs), and key performance indicators (KPIs). They often reflect what the organisation wants, such as a low cost of operation, rather than what customers value. External measures reflect customer expectations in three areas: time (what timescale counts as excellent, desirable, or acceptable), prices, and quality (accuracy, effectiveness, usability, and support). Measures should be allocated to each task and aggregated, because a delay or quality problem in one task can prevent the whole process from meeting its requirements.

If checking availability must take place within 24 hours of the customer's request, recording the order within a further 12 hours, and delivery within a further 24 hours, a request takes no more than two and a half days. That satisfies customers who expect ordered items within three working days but not those who expect them within two. Estimating a timeline is difficult, because it depends on task duration, resources, transaction volumes, rework, queues at hand-offs, and interruptions. Trade-offs are also common, because adding resources to save time increases cost.

Measures also shape behaviour, particularly when incentives are attached to targets. Sales staff rewarded for volume may offer discounts that meet the target but reduce overall profit. This effect, known as sub-optimisation, shows that improved performance in one area can come at the expense of another.

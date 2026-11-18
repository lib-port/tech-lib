# Chapter 8: Decomposing Goal

earlyGoal decomposition divides a broad business objective into smaller outcomes that each offer customer value. It helps organisations deliver benefits incrementally, learn from experience, and adjust their investment while retaining the overall objective.

Business outcomes often depend on work across several departments. End-to-end processes connect those contributions, forming value streams that deliver products or services. Expanding each department independently does not necessarily increase sales or improve customer outcomes.

## Goals and supporting tasks

Goal decomposition identifies smaller outcomes that can be delivered. Functional decomposition identifies the steps, resources, and rules needed to perform work. It helps explain how to achieve an agreed goal, but its individual tasks may provide no customer value until combined.

Functional analysis assumes that the intended result and its purpose are understood, with a reasonably stable context. Dividing work solely by function can produce increments that cannot yet be deployed because the customer still lacks a complete, usable outcome.

For example, buying café equipment supports drink service, while serving a cup of coffee achieves a customer goal. Equipment purchases alone cannot demonstrate that the service works. Selecting a smaller goal first can also reduce the equipment and work required.

A useful smaller goal has a clear purpose, delivers value independently, and contributes to the wider objective.

## Learning through incremental delivery

Prospective café owners who lack experience may be uncertain about passing trade, customer preferences, and viable prices. Committing immediately to a fully equipped café exposes them to substantial costs before these assumptions are tested.

Their broader ambition can instead be divided into serving hot drinks, cold drinks, and snacks. Serving hot drinks can be divided further into serving tea, coffee, or hot chocolate, with simpler options delivered first. Each option supplies a drink that customers can use, while providing evidence to guide decisions about the café's eventual scope.

An initial stand offering tea and instant coffee provides a usable service while revealing demand. Later investment can respond to customer requests and evidence of commercial potential.

Limited time and funding make prioritisation necessary. Early results may justify expansion, change priorities, or indicate that further work should stop.

## Goal levels

Alistair Cockburn's goal levels distinguish outcomes from supporting tasks:

| Level | Purpose | Café example |
| --- | --- | --- |
| Cloud | Strategic business outcome | Open a profitable café |
| Kite | End-to-end process goal | Serve hot drinks |
| Sea | User goal, usually achievable by one person | Serve instant coffee |
| Fish | Supporting task with no independent customer value | Buy coffee granules |

For incremental delivery, goals remain at sea level or above. Fish-level tasks support delivery but do not themselves demonstrate achievement of a customer goal.

## Architecture, iterations, and releases

Goals identify the capabilities required within an organisation's business architecture, which describes its value streams and capabilities. Modular architecture groups these capabilities into services that each contain the functions needed to deliver their outcome. Defined interfaces allow the modules to interact while remaining largely independent. A payment service, for example, may be provided internally or externally and reused across several value streams.

Prioritised goals guide iterations and releases. Broad goals expressed in business use cases or epics may need further decomposition. Achieving them can require changes across the business, including software. In software development, user stories should describe useful customer or business outcomes small enough to complete within an iteration. Sea-level goals commonly define these iterations. Business analysts maintain the link between the outcomes delivered and the overall objective.

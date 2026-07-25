# CCP-001 — Motivation

## The Question

The central question behind CCP is not how information should be exchanged.

It is:

> What properties must a cognitive process satisfy in order to survive a change of entity?

## Why this matters

A cognitive process may begin in one entity and continue in another.

Participants may include humans, language models, software agents, services, robots or organizations.

If the process loses its identity whenever a participant changes, cognitive interoperability does not exist.

## Observation

Existing protocols already transport information.

HTTP, MQTT, SMTP, Git, gRPC, MCP and many others solve communication problems.

CCP does not seek to replace them.

CCP seeks to define the invariant properties that must remain true regardless of the transport, storage technology or execution environment.

## Working Hypothesis

Cognitive interoperability is achieved not by inventing another transport protocol, but by defining a shared semantic model that existing protocols can carry.

## Consequences

The primary concern of CCP is cognitive continuity.

Context, messages, memories and artifacts are consequences of that continuity, not its definition.

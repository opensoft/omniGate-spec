# ring-rules Specification

## Purpose
The ring rules decide whether a machine in a shared group may take a job. This says how
omniGate-code publishes them to other components, how its copy and the one in openXfoundry-code
stay the same until every user has moved, and how the rules are tested without anything else.

## Requirements

### Requirement: One published ring rule interface

omniGate-code SHALL publish the ring rules through the module `omnigate.ring_rules`. Other
components SHALL NOT import any other omniGate module for them. The module SHALL carry an
interface version. That version SHALL go up when an existing user has to change something.

#### Scenario: A component checks an example
- **WHEN** a component takes an example from the module and asks both readers for a decision
- **THEN** it can compare both with the expected decision without importing an inner module

#### Scenario: An inner module changes
- **WHEN** an inner module is renamed and the published names still behave the same
- **THEN** no user has to change anything and the interface version stays the same

#### Scenario: A published name goes away
- **WHEN** a release removes a published name or changes what it does
- **THEN** the interface version goes up and the release's list of changes says so

### Requirement: The copies stay the same until every parent has moved

omniGate-code SHALL record the source repository, commit and digest of each file that it
copies. Until openXfoundry, openXmuscle and openXfactory use the published interface, the
ring rules here and in openXfoundry-code SHALL stay the same. During that time only a
mistake MAY be corrected, and the correction SHALL be made in both copies.

#### Scenario: Someone edits a copied file
- **WHEN** a ring rule file here differs from its recorded source
- **THEN** omniGate-code's tests fail and name the file

#### Scenario: A mistake is found early
- **WHEN** a mistake in the ring rules has to be corrected before every parent has moved
- **THEN** both copies get the same correction and the recorded source is updated

### Requirement: The ring rules are tested alone

The tests of the ring rules SHALL pass without a network connection and without any other
Foundry repository, once the listed dependencies are installed.

#### Scenario: There is no connection
- **WHEN** the tests and the comparison of all examples run without a network connection
- **THEN** they pass with 40 families, 90 variants, 144 steps and no differences

#### Scenario: Another component is imported
- **WHEN** a change makes omniGate-code import code from another Foundry repository
- **THEN** omniGate-code's tests fail

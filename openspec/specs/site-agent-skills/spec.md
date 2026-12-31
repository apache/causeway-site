# Site agent skills Specification

## Purpose

Provide local OpenSpec skills for staging maintainers and keep routine checks separate from publishing.

## Requirements

### Requirement: Local site skills

The staging source tree SHALL ship nine reviewed skills, resources, standards, notices and a revision lock as ordinary files.

#### Scenario: Discover and repeat

- **WHEN** Codex or Pi starts in a fresh checkout without global Causeway skills
- **THEN** each shared skill appears once from that checkout and workflow references resolve locally
- **AND** reapplying the locked revision preserves file hashes, modes and initial working tree status

### Requirement: Publishing boundaries

The asf-staging branch SHALL maintain its own verification guidance separately from the shared inventory.

#### Scenario: Verify without publication

- **WHEN** a contributor follows AGENTS.md for an agent-only change
- **THEN** the instructions distinguish maintained tools from generated material and address the latest directory and tracked Node dependencies
- **AND** checks require no copy, index rebuild, credential access or deployment
- **AND** adoption preserves all pre-existing tracked files and the other branch tips

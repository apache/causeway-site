## Why

The asf-site branch combines maintained publishing tools with generated Causeway pages.
Step 4d of [CAUSEWAY-4088](https://issues.apache.org/jira/browse/CAUSEWAY-4088) gives maintainers local OpenSpec skills and safeguards for production work.

## What Changes

- Install the pilot distribution and lock as ordinary files at the repository root.
- Document local checks and the effects of preview, copy and publishing operations.
- Verify isolated discovery and preserve every existing tracked file.

## Capabilities

### New Capabilities

- site-agent-skills covers branch-local discovery and safe verification.

### Modified Capabilities

None.

## Impact

Keep the other site branches, generated files, publishing configuration and scripts unchanged.
OpenSpec remains optional.

# Contributing to RailRuntime

Start with the [ecosystem roadmap](https://github.com/railruntime/architecture/blob/main/ROADMAP.md) and the component README and roadmap. Current work focuses on a [local roster](https://github.com/railruntime/server/blob/main/ROADMAP.md). Keep longer-term proposals brief until work begins.

## Propose a change

Open an issue before substantial work. Describe the problem, alternatives, affected devices and how to demonstrate success. Use the [RFC process](https://github.com/railruntime/architecture/tree/main/rfcs) for cross-component changes. Record the outcome in an architecture decision record. Coordinate message changes in protocol and link the affected repositories.

## Prepare a pull request

1. Branch from main in the affected repository. Keep each change focused and link dependent changes.
2. Update the relevant roadmap and documentation. Use stable logical IDs, explicit units and versioned interfaces. Preserve offline operation.
3. Report reproducible checks, failures and untested assumptions. For hardware, include equipment revision, conditions, instruments and limits. Label experimental work clearly. Start with simulation or isolated fixtures.
4. Address startup, communication loss, emergency stop and recovery for control changes. Flag any dependency on the server. Never infer track clearance from RFID alone.

Remove secrets and private layout data from logs. Follow [security guidance](SECURITY.md) for vulnerabilities. Keep untrusted pull requests off private hardware runners.

## Licensing contributions

Submit original work under the applicable license for the files you change. You retain your copyright. Check the repository README and [component policy](https://github.com/railruntime/architecture/blob/main/LICENSE_REVIEW.md) for mixed repositories. Use the matching SPDX identifier where the format allows comments. Keep existing attribution and notices.

Identify imported code, designs, fonts, documentation and generated material in the pull request. Include the upstream URL, version, license, modifications and required notices. Only contribute material you have permission to share on those terms. Flag unclear rights before merging. Brand assets require separate authorization.

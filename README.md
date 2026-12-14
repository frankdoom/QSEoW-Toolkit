# QSEoW Toolkit

**A collection of tools and utilities for Qlik Sense Enterprise on Windows (QSEoW).**

QSEoW Toolkit is a central directory of scripts and utilities designed to support Qlik Sense Enterprise on Windows administration, development, troubleshooting, and maintenance.

Each tool is maintained in its own GitHub repository, with independent documentation and usage instructions. This repository acts as a **single entry point** to discover them.

## Tools

### Backup & Recovery

| Tool | Description | Technology |
| --- | --- | --- |
| [QSEoW-App-Backup](https://github.com/frankdoom/QSEoW-App-Backup) | Create backup copies of Qlik Sense applications, optionally including data, publishing to a stream, and retaining the exported QVF file. | PowerShell, Qlik-CLI |

### Development & Administration

| Tool | Description | Technology |
| --- | --- | --- |
| [QSEoW-Script-Compare](https://github.com/frankdoom/QSEoW-Script-Compare) | Compare Qlik Sense application load scripts to identify differences between versions. | See project repository |

### Monitoring & Performance

*No tools listed yet.*

### Metadata & Governance

*No tools listed yet.*

> More utilities may be added as they become available. Only tools with an actual repository are listed above.

## Getting started

1. Browse the categories above and choose the utility you need.
2. Open the linked repository.
3. Read its README for prerequisites, configuration, examples, and limitations.
4. Download or clone that tool's repository and follow its instructions.

**Example:** To create a backup copy of a Qlik Sense application, start with [QSEoW-App-Backup](https://github.com/frankdoom/QSEoW-App-Backup).

## Scope

The toolkit focuses on practical tasks related to **Qlik Sense Enterprise on Windows**, such as:

- Application backup and recovery support.
- Reload monitoring and performance analysis.
- Application metadata extraction and governance.
- Administration and development automation.

These are areas of interest for the collection, **not a claim that every capability is currently implemented**.

## Repository structure

This repository is an **index**, not a monorepo. Individual tools remain separate to allow independent versioning, installation, issue tracking, and documentation.

For a particular tool, report issues or suggest enhancements in its own repository whenever possible.

## Compatibility and safety

- Check each tool's README for its supported Qlik Sense and dependency versions.
- Review scripts and required permissions before running them against production environments.
- Test potentially disruptive operations in a non-production environment first.
- Follow your organization's security and backup policies. These utilities do not replace a full Qlik Sense backup and disaster recovery strategy.

## Maintainer

Created and maintained by [frankdoom](https://github.com/frankdoom).

## License

Each tool may have its own license. Refer to the individual repository for applicable terms. No license is implied for this index repository unless a `LICENSE` file is added.

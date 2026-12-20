# Retro Metal Project: catalog

The catalog that the RETROMETAL launcher reads to list, download and update its programs for the Raspberry Pi 3, 4
and 5.

- `catalog.txt`: the programs, their versions and where to download them.
- `catalog.sig`: its signature. The launcher checks it with the keys built into it and refuses any catalog I haven't
  signed.

The launcher reads it from https://retrometalproject.github.io/catalog/catalog.txt. Each program, and its source code,
lives in its own repository in this organisation.

## Project rules

Read this before opening an issue.

### What this project is

This is a personal project, made by me and for me. It is not a community project.

### Bug reports

Bug reports are welcome. Open an issue and include:

- The program and its version.
- Raspberry Pi model.
- Video output: HDMI or composite.
- Steps to reproduce the bug.
- What you expected to happen and what happened.

I may fix a bug later, or not at all.

### Suggestions

You can suggest ideas in an issue. A suggestion is not a commitment: it may never be implemented, and I may not reply to it.

### Code contributions

I don't accept code contributions: no pull requests, no patches, no modified versions for me to merge.

### Pace and planning

There is no public roadmap and there are no dates. I decide what goes in, when and how. Don't ask for timelines.

### Modified versions

The GPL (version 3 or later) allows you to modify and redistribute the code. If you do:

- Use a different name. Don't use this project's name.
- Make it clear that it is a modified version and not the official one.
- Share your source code with your version, as the GPL requires.
- Support for your version is your responsibility.

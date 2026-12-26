# Retro Metal Project: catalog

The catalog that the RETROMETAL launcher reads to list, download and update its programs for the Raspberry Pi 3, 4
and 5.

- `catalog.txt`: the programs, their versions and where to download them.
- `catalog.sig`: its signature. The launcher checks it with the keys built into it and refuses any catalog I haven't
  signed.

The launcher reads it from https://retrometalproject.github.io/catalog/catalog.txt. Each program, and its source code,
lives in its own repository in this organisation.

## About this repository

This is the list of programs the RETROMETAL launcher reads. It is a personal project, and its development doesn't happen here.

- **Bug reports** and **suggestions** about a program go in that program's own repository. A problem with the catalog itself is welcome in the issues here. I may fix it later, or not at all, and I can't always answer.
- **Code contributions:** I can't accept pull requests, and I can't add other people's programs to this catalog. Thank you for your interest.
- **Plans:** there is no public roadmap, and there are no dates.
- **Games and ROMs:** please don't ask for them or share them in the issues.

# Developing/Maintaining the Workflow distribution

This is intended as a developer handbook for developers and maintainers of the Workflow distribution.

This document is a collection of notes and are always WIP.

Feedback additions, corrections and suggestions are more than welcome.

## Development

## Releases

### Release Process

1. Bump all versions in `lib/` using `find lib -name "*.pm" |xargs perl -pi -e 's/1\.61/1\.62/'`

1. Close the changes (`Changes.md`) file

  1. Insert proper version number in Changes file
  1. Insert date in Changes file

2. Clean the directory and prepare the for the build

```bash
$ dzil clean
```

3. Make sure **all** tests pass

```bash
$ dzil test --author --release
```

4. Create and ship the distribution file

Do note that this step requires `MAINT` (maintainer) or `COMAINT` (co-maintainer) permission on PAUSE (CPAN) in order to succeed.

```bash
$ dzil release
```

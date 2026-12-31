# AGENTS.md

For everyone who changes the code of **containers**, people and AI agents. What is the same in every repository of the
family is in [the standard of capikit](https://github.com/capikit/.github/blob/main/STANDARD.md). Here:

- **It knows no program by name.** Names, folders and settings are given by who uses it.
- **It does one thing.** What only one program needs stays in that program.
- Before 1.0.0 a name can change. The tools of capikit that use it are corrected together.
- It has what is used, not all that Docker can do. A new call comes with a test of what it asks Docker.
- An answer of Docker is read with a limit.
- **Docker is a trademark.** The name says what this works with, never what this is.
- `DOCKER_TEST_IMAGE`, an image that is already here, also tries it on the Docker of this computer.
- Nothing private in the code, the tests or the messages. No target of the Makefile deletes files.

`make build`, `make test`, `make cover` (the total coverage) and `make check` (all the checks).

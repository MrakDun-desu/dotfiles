---
name: designer-commands
description: This skill should be used to decide which commands to use in the designer repository to check, test, and perform other operations with the code.
---

<!-- Tip: Use /create-skill in chat to generate content with agent assistance -->

For checking whether the code doesn't have any compiler errors, use `bun check:rs`. It exits with a non-zero status if there are errors - if it returns 0, there shouldn't be any output.
For checking whether the code conforms to all linter rules, use `bun lint:oxlint`.
For checking all the compiler and linter warnings, use `bun lint`.

When testing, instead of running tests directly with vite, use `bun test`.

When trying to deploy a certain package or execute scripts for it, instead of using the commands directly from the target package, use `bun <package_name> <command>`. `package_name` can be any of the packages with a `manage.ts` script in the scripts directory, and the commands available can be checked with a `bun <package_name> --help`. The standard commands that almost every package has are `bun <package_name> up [--no-build] [--no-dev]` (starts a docker container running the package code) and `bun <package_name> down` (stops the docker container running the package code if it exists).

Before executing any commands that are not defined here, first check the root `package.json` file if it doesn't already support an equivalent command.

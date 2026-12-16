# Repository guidance

## Keep intact

The Compose example is a fenced YAML block in `README.md`, not a tracked Compose file. Do not change host-volume behavior or service ports without explaining the effect.

## Verify changes

Copy the example into a temporary file and run `docker compose -f <file> config --quiet`. Do not start a container against the documented host data directory just to validate the example.

## Finish the task

State the intended result, scope and acceptance check before changing behavior. Use the smallest diff that satisfies the check. If one approach is blocked, try an in-scope alternative and report exactly what remains unverified. Use long runs only with a measurable finish line and a time limit.

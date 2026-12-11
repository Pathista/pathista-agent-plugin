# Pathista

Run your saved workflows step by step. You save a process once, such as a release checklist, a QA pass or a code
review routine. When you start it, Claude sees only the current step, and each checklist item closes only with
evidence (the command it ran, the test output, the file it wrote). The run's position and history stay in your Pathista
account, so you can follow every step on the run page and continue the run later.

The plugin connects Claude to the Pathista MCP server and adds two skills:

- `run-workflow` runs a saved workflow: start, do the step, close the todos with evidence, advance, finish.
- `make-workflow` turns a process you describe into a workflow: draft, validate, save.

A free Pathista account is enough to try it. Sign in when Claude first uses the server.

## Try it

```
> make a release checklist workflow: tests, changelog, version bump, tag, deploy, smoke test
> start my release checklist for 2.4.0
```

## Privacy

The plugin itself stores nothing. The server keeps your workflows and runs in your Pathista account.

## License

MIT

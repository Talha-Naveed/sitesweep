# Repository instructions

## Documentation maintenance

Update the documentation every time the behavior of the project changes. A change is not complete until it includes matching documentation updates in the same commit or pull request.

Apply this rule to:

- CLI commands, arguments, flags, output, and exit codes
- Configuration fields, defaults, merging behavior, and validation
- Supported page sources, target-site connections, and network behavior
- Generated files, dashboard behavior, and comparison rules
- Node.js entry points or public APIs, if any are added

Keep documentation in this repository:

- Update `README.md` for installation, quick-start, and high-level behavior changes.
- Update `docs/cli.md` for command-line behavior.
- Update `docs/configuration.md` for configuration fields and examples.
- Update `docs/api.md` for public interfaces and HTTP/API behavior.
- Update `examples/*.mjs` when a documented option is introduced or an example field becomes invalid.

Do not describe example-site JSON APIs as APIs implemented by sitesweep. Public Node.js module exports, HTTP endpoints, and the configuration options that call an external target API must be documented separately.

Documentation style:

- Use clear headings, short introductions, and task-oriented sections.
- State defaults and valid values explicitly.
- Use neutral, accessible language and restrained formatting.
- Include executable examples and show the expected result when it is not obvious.
- Keep configuration examples valid ESM with `export default`.
- Prefer prose and definitions over promotional wording or decorative tables.

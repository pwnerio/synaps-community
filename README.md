# synaps-community

Community WASM vulnerability-detection modules for the [PWNER](https://pwner.io) scanner.

Install and update modules with `pwner scanner install <name>` and
`pwner scanner update`. Each module runs in a Wasmtime sandbox with fuel limits
and memory caps.

## Writing a module

Use the `pwner-scanner-guest` SDK. A module implements the `Context` trait and
compiles to `wasm32-unknown-unknown`. The guest SDK docs are at
[docs.pwner.io](https://docs.pwner.io/).

## Links

- [pwner.io](https://pwner.io): PWNER website
- [pwnerio/PWNER](https://github.com/pwnerio/PWNER): community hub for
  issues, discussions and releases
- [X / Twitter](https://x.com/pwnerio): @pwnerio
- [LinkedIn](https://www.linkedin.com/company/pwner-cyber): PWNER Cyber

## License

MIT. Modules remain the property of their authors.

# Contributing to fast-clean

Thank you for your interest in contributing to fast-clean. Bug reports, documentation improvements, tests, and focused performance or compatibility improvements are welcome.

## Project principles

- Keep the package lightweight and free of runtime dependencies.
- Preserve existing behavior and backward compatibility where possible.
- Keep the public API simple and predictable.
- Avoid unnecessary allocations and performance regressions.
- Include regression tests for bug fixes and tests for new behavior.

## Reporting bugs and suggesting changes

Before opening an issue, check [existing issues](https://github.com/Youssef93/fast-clean/issues). Include the package and Node.js versions, a minimal reproducible example, expected behavior, and actual behavior.

For substantial API changes or new features, open an issue before implementing the change so the approach can be discussed.

For potential security vulnerabilities, follow [SECURITY.md](SECURITY.md) instead of posting details publicly.

## Local development

Fork the repository, clone your fork, and create a branch for your change. Use a maintained Node.js version compatible with the current development tools and npm.

```bash
npm ci
npm test
npm run build
```

The implementation lives in `index.js` and `src/`, the test suite in `test/`, and the generated CommonJS bundle in `index.cjs`. Update `index.d.ts` when public TypeScript declarations need to change. Make implementation changes in source files rather than editing the generated bundle by hand.

## Submitting a pull request

- Keep changes focused and follow existing code conventions.
- Include relevant tests, covering mutating and non-mutating behavior when applicable.
- Run the tests and build before submitting.
- Rebuild the bundle when implementation changes require it.
- Update documentation and the changelog when appropriate.
- Describe the change, its motivation, and how it was verified.
- Follow the [Code of Conduct](CODE_OF_CONDUCT.md).

Contributions are licensed under the project's [ISC license](LICENSE).

Thank you for helping improve fast-clean!

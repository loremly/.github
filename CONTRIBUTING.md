# Contributing

Thanks for helping make Loremly better.

## Ways to help

- **Report a bug.** Include the version, the code or command you ran, and what you expected.
- **Suggest a feature.** A new word theme, preset, output format or image style. Explain what you'd use it for.
- **Send a pull request.** For anything bigger than a small fix, open an issue first so we can agree on the approach.

## Pull requests

1. Fork the repo and create a branch from `main`.
2. Install, build and run the tests:
   ```bash
   npm install
   npm run typecheck
   npm run build
   npm test
   ```
3. Add a test for any change in behaviour.
4. Keep each pull request to one change, with a short, clear title.

## Ground rules

- **No runtime dependencies.** loremly has none, and that's a feature. `sharp` stays an optional peer dependency.
- **Same output everywhere.** The same options and seed must give the same text in the package, on the website and from the API. Don't change seeded output without a good reason, and call it out in the pull request if you do.
- Be kind and assume good intent.

By contributing, you agree your work is released under the MIT license.

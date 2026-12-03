# Development workflow

## Working on a feature

1. Read the relevant product and architecture documentation.
2. Inspect the existing implementation and package versions.
3. Identify the smallest useful change.
4. Implement the change using existing conventions.
5. Test the affected screen or behavior.
6. Run TypeScript, Expo, lint, and test checks that are configured.
7. Review the diff and remove debug code.
8. Update documentation if behavior or architecture changed.

## Before installing a package

- Check whether the capability already exists in the project.
- Check whether an existing dependency already solves the problem.
- For Expo/native dependencies, use `npx expo install <package>` to select an SDK-compatible version.
- Avoid installing optional feature packages before the feature is scheduled.

## Local development

```bash
npm install
npx expo start
```

Check the actual `package.json` scripts and README if the project uses a different package manager or setup.

## Environment configuration

Keep a `.env.example` with placeholder values only. Do not commit `.env`.

For physical-device testing, a development computer's `localhost` is not the phone. Configure a LAN-reachable API address or use an appropriate development tunnel.

## Completion checklist

- [ ] Requested behavior is implemented.
- [ ] Loading, empty, error, and success states are handled where relevant.
- [ ] Small-screen and safe-area behavior is considered.
- [ ] No secrets or personal data are logged.
- [ ] No unrelated files or dependencies were changed.
- [ ] TypeScript and relevant project checks pass, or failures are documented.
- [ ] Documentation is updated when necessary.

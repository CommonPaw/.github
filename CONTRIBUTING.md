# Contributing

Thank you for helping.

- **Bugs:** open an issue in the tool's repository with your macOS version, your Mac model and the steps to see it.
- **Ideas:** open an issue before writing a large change, so that we can agree on it first.
- **Pull requests:** keep each one to a single change. Build with `./build.sh` and run the tool's own checks (see its README).

What we look for:

- Native code, with few dependencies.
- No polling when macOS can tell us. A feature that is off holds no listener, timer or process.
- Permissions only when the person uses the feature that needs them, and no data sent anywhere without saying so.

Never put personal data, keys or credentials in an issue or a commit. Check screenshots too.

By contributing you agree that your work is under the license of the repository it goes to.

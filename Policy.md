# Trusted Auditors

Composable maintains the following policy for trusting external and internal parties:

1. Employees whose identity we know are trusted at level `high`.
2. Prominent Rust and Crev members are trusted at level `high`. We use their compilers and tools after all.
3. Parity is trusted at level `high`. They write our main framework, and it will be infeasible to keep up with their output.
4. Contributors are trusted at level `medium`. They do not contribute professionally, and we do not expect the same security standards from them.

# Becoming Trusted

Contact us through the discussions page to be added to our set, with your crev-proofs repository linked. Please ensure the following when requesting this status:

- Enable 2FA.
- Always [sign](https://docs.github.com/en/authentication/managing-commit-signature-verification/signing-commits) commits in your own work.

Do not apply with an account that you do not own, as we are trusting you as a person, not the company you work for.

# Becoming Distrusted

We will remove you from the web-of-trust if:
- You participate in black-hat hacking.
- Implement backdoors in open-source software.

We do not audit for bugs, only for expressly malicious code. Actually verifying the correctness of dependencies is a much more difficult problem. Lack of test coverage should be noted however.
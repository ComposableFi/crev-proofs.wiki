# Setup

Make sure to follow the installation [guide](https://github.com/crev-dev/cargo-crev) and add this repository to your list of trusted auditors. We maintain strict checks on our trusted set.

```
cargo crev trust https://github.com/ComposableFi/crev-proofs --level high
``` 

This will immediately add Rust and Crev core members to your set of auditors, as well as other parachain teams. Read more on our policy for adding members [here]().

# Check

From the root of your workspace, run 

```
cargo crev verify --show-all
```

This should show that many of your dependencies have had 0 audits (which should rightfully frighten you). This prevents you from adding this step to CI for now. However we are working hard to get them all checked.

If you see any warnings, make sure to immediately audit and upgrade the dependency itself, as it might contain bugs, malicious code or backdoors.
# Commit Conventions

## Contract changes are fixes, for now

The Sequeless REST and Hydra contract is still being defined and is not yet solid. Until the owner declares it solid, a commit that changes behaviour clients rely on uses the `fix` type, which is a patch, not `feat`.

- Do not mark such a commit as breaking. Use no `!` after the type and no `BREAKING CHANGE:` footer.
- Describe the new behaviour plainly in the commit body, so a reader can see what clients must now send.

Example: `fix(api): require a version to delete an object`.

This rule applies in every Sequeless repo. It is temporary and is tracked in [sequeless/sequeless-home#20](https://github.com/sequeless/sequeless-home/issues/20). Remove this file when the owner declares the contract solid.

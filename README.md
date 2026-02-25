# go.fun

Contains a tracked `sendemail-validate` hook script with TODO placeholders
from Git's sample hook replaced by real validation checks.

## Hook checks

- Cover letters must contain non-blank content.
- Patches must apply cleanly and pass whitespace checks.
- Applied commits must include a `Signed-off-by:` trailer.
- The full applied series must pass `git fsck --strict`.

## Usage

```sh
cp sendemail-validate .git/hooks/sendemail-validate
chmod +x .git/hooks/sendemail-validate
```
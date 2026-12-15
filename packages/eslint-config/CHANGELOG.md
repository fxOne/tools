# Change Log

All notable changes to this project will be documented in this file.
This project adheres to [Semantic Versioning](http://semver.org/).

## To Be Released

## 6.0.0

- **BREAKING CHANGE**: Update `@stylistic/eslint-plugin` to `^6.1.0`. Its
  formatting rules report code the 5.x rules accepted — `list-style` folds a
  dangling `,\n)` after a multi-line argument, `indent` now checks the
  indentation of object property values, `dot-location` defaults to `property`,
  `no-multi-spaces` no longer exempts aligned properties. Run `eslint --fix`
  after upgrading. Requires Node.js `^20.19.0 || ^22.13.0 || >=24`
- `@fxone/eslint-config/tailwind` also rejects `uppercase`: the shared look has
  no uppercase eyebrow labels
- Update `eslint-plugin-better-tailwindcss` to `^4.12.0`,
  `eslint-plugin-sort-keys-shorthand` to `^5.1.2` and `typescript-eslint` to
  `^8.76.0`
- TypeScript 7 is not supported yet: `typescript-eslint` accepts
  `typescript <6.1.0`, so the peer range stays `^5.0.0 || ^6.0.0`

## 5.1.0

- Add `@fxone/eslint-config/tailwind`: the Tailwind rules for apps on
  `@fxone/ui`, built on `eslint-plugin-better-tailwindcss`. It rejects what
  breaks the one look the apps share — palette colours, `dark:` colour
  overrides, faded text, arbitrary sizes and spacing, radii other than
  `rounded-md` / `rounded-lg` / `rounded-full`, `font-bold`, wide tracking,
  `space-*`, gradients — and folds `h-4 w-4` into `size-4`
- Opt-in: the default export is unchanged; `tailwindcss` is an optional peer
- Raise `typescript-eslint` to ^8.72.0, `eslint-plugin-react-hooks` to ^7.1.1
  (its recommended set drops `component-hook-factories`, adds nothing) and
  `eslint-plugin-sort-keys-shorthand` to ^5.1.1

## 5.0.0

- **BREAKING CHANGE**: Move `@eslint/js` to peer dependencies
- Users must now install `@eslint/js` manually, next to `eslint`
- The config imported `@eslint/js` without ever declaring it, so consumers with
  a strict `node_modules` layout failed with `Cannot find package '@eslint/js'`
- **BREAKING CHANGE**: Drop `eslint-config-prettier` and `eslint-plugin-prettier`
- `@stylistic` is the formatter; `eslint --fix` replaces a Prettier run. Projects
  that still run Prettier next to this config will now see the two fight
- `eslint-config-prettier` sat before the `@stylistic` block, which re-enabled
  the 63 rules it had just switched off — it only ever suppressed
  `no-unexpected-multiline`, which is active again now
- `eslint-plugin-prettier` was a dependency that the config never imported
- Remove the `@stylistic/indent-binary-ops: 0` override, which the `@stylistic`
  block behind it overruled — the rule was on regardless, and stays on

## 4.1.1

- update dependencies

## 4.1.0

- remove typescript as a dependency

## 4.0.0

- **BREAKING CHANGE**: Update ESLint peer dependency to v10 (`^10.0.0`)
- Update `@stylistic/eslint-plugin` to `^5.10.0`
- Update `eslint-plugin-prettier` to `^5.5.5`
- Update `eslint-plugin-sort-keys-shorthand` to `^5.0.0`
- Update `typescript-eslint` to `^8.57.0`

## 3.0.1

- Fixing usage of flat react hooks rule

## 3.0.0

- Adjust rules
- Update eslint-plugin-react-hooks to v7

## 2.1.2

- Fix rule

## 2.1.1

**Bug Fix**: Corrected the order of ESLint configurations to ensure the `curly` rule is properly enforced. The `eslint-config-prettier` preset is now correctly placed at the end of the configuration array to prevent it from overriding other rules.

## 2.1.0

-   **New Rules Added**:
    -   Enforced consistent curly brace usage for all control statements by adding the `curly: "error"` rule.
    -   Standardized operator placement by including the `@stylistic/operator-linebreak: ["error", "after"]` rule, which requires the operator to appear at the end of the line.

## 2.0.0

- **BREAKING CHANGE**: Move ESLint to peer dependencies
- Users must now install ESLint manually
- This prevents ESLint version conflicts between projects
- Updated installation instructions in README

## 1.5.1

- disable promise rules

## 1.5.0

- update dependencies

## 1.4.4

- adjust rules

## 1.4.3

- set `braceStyle: '1tbs'`

## 1.4.2

- set `arrowParens: 'always'`

## 1.4.1

- adjust rules

## 1.4.0

- add `@stylistic/eslint-plugin`

## 1.3.2

- Fixing issues with eslint 9

## 1.3.1

- Fixing issues with eslint 9

## 1.3.0

- Update to eslint 9

## 1.2.0

- Remove `@typescript-eslint/indent` as the project is using prettier

## 1.1.1

- Upgrade dependencies

## 1.0.0

- Initial release

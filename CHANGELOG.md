# Changelog

All notable changes to this project are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). The project has no tags or
releases (the `package.json` version is 0.5.1), so entries are grouped by date.

## [2024-09-22]

### Changed

- Hooks documentation reorganized into tabs, with new checkbox and label UI components and updated global
  styles, plus a `/legacy` page.

## [2024-09-21]

### Added

- Dynamic hooks in the playground.
- Pressing Enter in the hook inputs triggers the Send button.

### Changed

- Refreshed global styles and Markdown rendering adjustments.
- README and TODO list updated.

## [2024-09-20]

### Added

- Available models fetched dynamically.
- "Copy code" button on the code snippets.

### Changed

- Pollinations component selection refactored together with the model integration.

## [2024-09-19]

### Added

- First version: a Next.js playground showing text, image and chat generation with `@pollinations/react`, with
  code snippets for each hook and parameters such as seed, model and image size.
- Open Graph image.
- Model selection for text generation.
- README with a feature list and TODO.

### Changed

- Code snippets rendered in a `<pre>` block.
- Type packages added; the pnpm lock file removed in favor of `package-lock.json`.

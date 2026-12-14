# linkedin-extension

## [0.6.0](https://github.com/onstash/linkedin-extension/compare/linkedin-extension-v0.5.10...linkedin-extension-v0.6.0) (2026-12-14)


### Features

* add shadcn UI and track profile feature ([#2](https://github.com/onstash/linkedin-extension/issues/2)) ([39a6c51](https://github.com/onstash/linkedin-extension/commit/39a6c511caa6a8658c7006e60817fc4c8997ddeb))
* **extension:** add context menu tracking & refine content parsing ([#6](https://github.com/onstash/linkedin-extension/issues/6)) ([c982110](https://github.com/onstash/linkedin-extension/commit/c9821102c8a274175c72197a502bcaa4e836bb52))
* initial commit ([f4fa21a](https://github.com/onstash/linkedin-extension/commit/f4fa21a145fafbf6c8879ee46448dca9da9e47c3))
* move state to zustand store ([#3](https://github.com/onstash/linkedin-extension/issues/3)) ([b72f54c](https://github.com/onstash/linkedin-extension/commit/b72f54c3e35e7043e1faf62820dc7d24a705ffbd))

## 0.5.10

### Patch Changes

- Fix WhatsApp phone number extraction issue where stale DOM elements from Single Page Application navigations were being retrieved.

## 0.5.9

### Patch Changes

- 5b8eddf, 6b21b43: Decouple WhatsApp messenger UI into its own component and restrict its rendering to Google Contacts page. 

## 0.5.8

## 0.5.3

### Patch Changes

- 10f148d: Bump version.

## 0.5.2

### Patch Changes

- 2f94d44: Refactor to state machine.

## 0.5.1

### Patch Changes

- 73f8430: Resolve highlighting race conditions and parsing.

## 0.5.0

### Minor Changes

- 69cb38d: feat(extension): add context menu tracking & refine content parsing

## 0.4.0

### Minor Changes

- 57d3149: feat(highlighting): implement robust degree highlighting with observers

## 0.3.0

### Minor Changes

- 8f0b3c5: Enhanced reliability of Instagram bookmark tracking, improved type safety, and added debug logging.

## 0.2.0

### Minor Changes

- b0b9890: Added conventional commit message prompt files. Renamed 'new_connection' to 'add_connection' in tracking logic and fixed formatting issues.

## 0.1.0

### Minor Changes

- dfe4145: feat: add bookmark tracking and improve store state naming & refactor: simplify track profile types and add start_conversation action

## 0.0.11

### Patch Changes

- f58a826: feat: add birthday and work anniversary profile tracking

## 0.0.10

### Patch Changes

- 282e5c5: refactor: add highlight lifecycle callbacks and update popup styles

## 0.0.9

### Patch Changes

- 9b2ba0b: fix: update store action names to match content script handlers

## 0.0.8

### Patch Changes

- 425ba72: feat: move state to zustand store

## 0.0.7

### Patch Changes

- a79e81f: fix: response from content.ts

## 0.0.6

### Patch Changes

- 89f7b17: feat: add track profile feature for new connections and DTM

## 0.0.5

### Patch Changes

- ad9c9b3: feat: add shadcn ui components with tailwind v4

## 0.0.4

### Patch Changes

- 6557f79: feat: add README.md

## 0.0.3

### Patch Changes

- ff91f42: feat: add linkedin connection highlighter with popup toggle

## 0.0.2

### Patch Changes

- add & fix changeset setup

## 0.0.1

### Patch Changes

- LinkedIn 1st & 2nd degree connection highlighter

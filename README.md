<img src="docs/assets/icon.svg" width="64" height="64" alt="">

# @dorsk/journey

Record a user journey once. Replay it as a QA test, an in-app guided tour, or screenshots and video for docs.

[![npm](https://img.shields.io/npm/v/@dorsk/journey)](https://www.npmjs.com/package/@dorsk/journey)
[![CI](https://github.com/DorskFR/journey/actions/workflows/ci.yml/badge.svg)](https://github.com/DorskFR/journey/actions/workflows/ci.yml)
[![license](https://img.shields.io/npm/l/@dorsk/journey)](LICENSE)

![journey check: three journeys pass](docs/assets/check.svg)

One declarative `.journey.ts` file per flow, run by one in-page engine in four modes:

| Mode | Who acts | What shows | Where |
|---|---|---|---|
| guide | the user | spotlight and card | the app, behind a flag |
| test | Playwright | nothing | CI |
| book | Playwright | numbered callouts | CI, writing docs |
| record | the author | the editor panel | any URL, no app change |

## Install

```sh
npm i -D @dorsk/journey @playwright/test
```

Node 24 or later for the CLI. `@playwright/test` is an optional peer: an app that only ships the guide installs `@dorsk/journey` alone.

## Quick start

```ts
import { defineJourney } from '@dorsk/journey';

export default defineJourney({
	id: 'create-note',
	title: 'Create a note',
	route: '/',
	steps: [
		{
			id: 'new',
			target: 'notes/new',
			do: { kind: 'click' },
			say: { title: 'New note', body: 'Open the form to create a note.' },
			expect: [{ visible: 'dialog' }],
		},
	],
});
```

```sh
npx journey record http://localhost:5173    # click through the app, get a .journey.ts
npx journey check                           # every journey resolves and runs
npx journey test                            # journeys as Playwright tests
npx journey book                            # screenshots, video, storyboard, markdown
npx journey pages                           # a screenshot per route and variant
```

Every command takes `--config <path>` (default `$JOURNEY_CONFIG`, else `journey.config.ts`) and `--help`.

## Documentation

[docs/reference.md](docs/reference.md): journeys, config, the in-app guide, captures, theming, CI, existing Playwright suites. [SPEC.md](SPEC.md) is the design.

## Limitations

- Early: the API moves until 1.0.
- `./runtime` and `./editor` are ES modules only.

## Development

```sh
npm install
npm test
```

## License

[MIT](LICENSE)

# Mastering waits and timeouts in Playwright

[![CircleCI](https://dl.circleci.com/status-badge/img/gh/CIRCLECI-GWP/playwright-waits-and-timeouts/tree/main.svg?style=svg)](https://dl.circleci.com/status-badge/redirect/gh/CIRCLECI-GWP/playwright-waits-and-timeouts/tree/main)

<p align="center"><img src="https://avatars3.githubusercontent.com/u/59034516"></p>

This project is a simple React application, built with [Vite](https://vite.dev/), with Playwright tests. It is designed to be a testing frontend and test repository for the "Mastering waits and timeouts in Playwright" tutorial for CircleCI.

It provides basic user behavior for a simulated login, fetching products, adding items to carts and also basic navigation.

## Prerequisites

- Node.js (the latest 22.x, 24.x or 26.x)

- npm (usually comes with Node.js)

## Installation

Clone the repository for this project using the commands below

```bash
git clone https://github.com/CIRCLECI-GWP/playwright-waits-and-timeouts.git
```

Navigate to the project directory in your terminal.

```bash
cd playwright-waits-and-timeouts;
```

Install the required dependencies for the application by running:

```bash
npm install
```

Install the required dependencies for the test repository, and the browsers Playwright uses, by running:

```bash
cd playwright;
npm install
npx playwright install --with-deps
```

## Running the application

To start the application on `http://localhost:3000`, run the following command from the project's root directory:

```bash
npm start
```

## Running Playwright tests

To run the tests, run the following commands from the project's root directory:

```bash
cd playwright;
npm test
```

Playwright starts the application for you (see `webServer` in `playwright/playwright.config.js`). If the application is already running on port 3000, Playwright reuses it. Run `npx playwright show-report` to open the HTML report.

## Details

This repo is built following a tutorial published on CircleCI blog under the CircleCI Guest Writer Program.

- Blog post: [Mastering Waits and Timeouts in Playwright][blog]
- Author's GitHub profile: [Waweru Mwaura][author]

### About CircleCI Guest Writer Program

Join a team of freelance writers and write about your favorite technology topics for the CircleCI blog. Read more about the program [here][gwp-program].

[blog]: https://circleci.com/blog/mastering-waits-and-timeouts-in-playwright
[author]: https://github.com/mwaz
[gwp-program]: https://circle.ci/3ahQxfu

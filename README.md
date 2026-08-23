# Financial Crime Supervision Office

## One-sentence benefit

Helps financial supervisors coordinate important money-laundering risk cases across teams and countries.

## Live demo

[Watch the product demo](docs/demo.webm)

## Screenshots

![Financial crime supervision workspace](docs/screenshot.png)

## Main features

- See active supervision cases and their owners.
- Search by institution, team or status.
- Add a new risk case with clear required information.
- Move work from draft to review and approval.
- See urgent cases and approved work at a glance.

## Technology used

The browser product uses React. A Java Spring Boot service stores and checks the shared records.

## Installation instructions

Install Node.js 22 or newer and Java 21 or newer. In one terminal, run `cd backend && mvn spring-boot:run`. In another terminal, run `npm ci && npm run dev`. Open the local address shown by the browser project.

## Commercial licensing/contact

This is a portfolio demonstration. For commercial use or collaboration, contact Amitesh2022 through the GitHub profile or open a repository issue.

## Business problem and users

Banks, supervisors and financial intelligence teams need one clear place to follow high-risk cases. This product is useful for supervision teams, case owners and managers who coordinate cross-border work.

## Key workflows

Review current risk cases, find a specific institution, add a new case, assign an owner and move the case towards an agreed decision.

## React highlights

React provides separate pages, forms, live lists and clear shared updates. Automated checks confirm that important screens continue to work.

## Java backend highlights

The Java service lists, searches, creates and updates supervision cases. It checks incoming information, returns clear errors and provides a health check.

## Architecture and state flow

The browser sends requests to the Java service. The service checks and stores the information, then sends the saved result back so every screen shows the same current data.

## Accessibility and responsive behaviour

The product uses clear labels, keyboard-friendly controls, readable status text and layouts that adapt to smaller screens.

## Verification commands

Run `npm test`, `npm run lint`, `npm run build` and `cd backend && mvn test package`.

## Project structure

The `src` folder contains the React product. The `backend` folder contains the Java service. The `docs` folder contains the screenshot and demo.

## Tradeoffs

Example records are kept in memory. A live service would use protected databases, identity checks and carefully controlled access.

## Roadmap

Add secure sign-in, institution profiles, risk scoring, audit history, protected evidence and multilingual case reports.

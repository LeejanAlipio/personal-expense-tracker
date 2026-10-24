# Personal Expense Tracker

A small, client-side single-page web app to track daily expenses — add, edit, list, and persist expenses in the browser using localStorage. Built with vanilla ES modules and bundled with Webpack as a learning/starter project.
![Project Image](./image.png)

## Live Preview
Visit the page here: [Personal Expense Tracker](https://personal-expense-tracker-5sma.vercel.app/)

## Features
- Add expenses with name and amount
- Edit and remove individual expenses
- Clear all expenses at once
- Totals and average displayed
- Persistence via localStorage (no backend required)

## Tech stack
- JavaScript (ES6)
- Webpack
- Eslint and Prettier

## Get started
Prerequisites: Node.js and npm.

1. Install dependencies and start the dev server:

  ```bash
  npm install
  npm run dev
  ```

2. Build a production bundle:

  ```bash
  npm run build
  ```

3. Lint the code:

  ```bash
  npm run lint
  npm run lint:fix
  ```

## Notes
- IDs are generated with `crypto.randomUUID()` in `src/modules/expense.js`; add a fallback if you need IE11/support for older browsers.
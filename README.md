# CRUD System

A small product manager that runs in the browser: add, edit, delete and search products, and they are still there after a reload.

**[Live demo](https://mazen323.github.io/CRUD-Syestem/)**

[![CRUD System: screenshot of the live demo](.github/preview.webp)](https://mazen323.github.io/CRUD-Syestem/)

## What it does

- Add a product with name, category, price and quantity
- Edit or delete any row, with a confirmation before deleting
- Live search across the table
- Each field validated before it is accepted, with a message when it is not
- Everything saved in `localStorage`, so no server is needed

## Built with

- JavaScript (DOM, `localStorage`, regular expressions)
- Bootstrap 5
- Font Awesome

## Run it locally

There is no build step.

```sh
git clone https://github.com/mazen323/CRUD-Syestem.git
cd CRUD-Syestem
npx serve .
```

Then open the address it prints. Opening `index.html` directly works too.

## About

One of my practice builds from 2023, before I moved on to client work with React.js, Next.js and Magento 2.

More of my work, including six products in production: **[my portfolio](https://mazen323.github.io/Mazen-Portfolio/)**.

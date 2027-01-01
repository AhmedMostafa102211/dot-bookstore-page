

# Dot Bookstore: Website Overhaul Proposal

**Author:** Ahmed Mostafa · **Group:** individual · **Date:** 1 January 2027

## 1. Today's site

The live page has a heading, a short intro, a list of three books and a "Notify me" email form. The book list is edited by hand in the HTML, there is no search, and the form does not save requests.

Three problems from my audit:

- **No main landmark**, which makes the page harder to navigate with a screen reader.
- **A browser error is logged to the console.**
- **No meta description**, so search engines get no summary of the page.

## 2. Lighthouse audit

Mobile Lighthouse run on the live page, 1 January 2027:

![Lighthouse scores](images/lighthouse-before.png)

| Category | Score | Top finding | Fix |
| --- | --- | --- | --- |
| Performance | 91 | Score is good but below 100 | Keep images small and re-test after each change |
| Accessibility | 97 | Document does not have a main landmark | Wrap the primary content in one `<main>` element |
| Best Practices | 96 | Browser errors logged to console: `/favicon.ico` 404 | Add a favicon link in `<head>` or a `favicon.ico` file |
| SEO | 90 | Document does not have a meta description | Add a `<meta name="description">` |

## 3. Goals

1. **Performance stays 90+ on mobile** with 20 real cover images on the page.
2. **Accessibility reaches 100**: a main landmark, alt text on every cover, and body text at WCAG AA contrast.
3. **SEO reaches 100**: every page has its own title and meta description.

## 4. Proposed pages and features

- **Home**: what the shop is and a few featured titles.
- **Catalogue**: search by title or author, and filter by language and availability.
- **Book page**: cover, author, price, availability and a "Notify me" button.
- **About** and **Contact**.
- **Notify me**: saves an email against a title and confirms to the customer.

**Static or full-stack.** Home, About, Contact and Catalogue stay static because they change rarely, load fast and are free to host on GitHub Pages. The catalogue is searched in the browser using one JSON file. Notify me needs an API and a database, because requests must be stored.

## 5. Tools

HTML, CSS and JavaScript in VS Code; Git and GitHub; GitHub Pages; a JSON file for the books; a hosted API and database (for example Supabase); Lighthouse.

## 6. Plan

- **Phase 1 (week 1):** fix the audit findings and get Accessibility, Best Practices and SEO to 100.
- **Phase 2 (week 2):** move the books into a JSON file and add search and filters.
- **Phase 3 (week 3):** add the Notify me API and database, then re-run the audit.

## 7. How we work

Every change starts on its own branch, never on `main`. It is pushed and opened as a pull request. Another developer reviews it and leaves a comment, the author pushes a fix commit, and the reviewer merges it.

## 8. Risks

- **The book list goes out of date.** The owner updates one JSON file, and changes are reviewed in a pull request.
- **Customer emails could be exposed or spammed.** Store only the email and title, keep secret keys out of the repo, and validate the form.

## Part A answers

**1.** The About page should be static because its content rarely changes. The catalogue can also be static at first, with books in a JSON file and search done in JavaScript. The Notify me form needs a full-stack solution, with an API and a database to save requests. This keeps the site fast and simple, and adds a backend only where data must be stored.

**2.** The 7.8 s load, caused by the 2.4 MB hero photo, hurts phone users, so I would resize and compress it. Light grey text and missing alt text hurt users with weak sight or screen readers, so I would darken the text and describe each cover. Loading over http:// puts visitors' data at risk, so I would serve the site over HTTPS. These come before SEO because they affect speed, access and safety.

**3.** First, the team fixes the current problems, because they affect visitors today. Second, it builds the searchable catalogue, which customers need most. Third, it adds the Notify me form, which depends on the book data. Each developer works on a separate branch and opens a pull request. Another developer reviews it before merging, so nobody's work is overwritten.

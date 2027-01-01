# Dot Bookstore: Website Overhaul Proposal

**Author:** Ahmed Mostafa · **Group:** solo · **Date:** 1 January 2027

## 1. Today's site

The current Dot Bookstore site is a set of hand-edited HTML pages that were written for a desktop screen. The book list is maintained by editing the page directly, so it goes out of date, and there is no search, no ordering path and no way for a customer to ask to be notified about a title.

Three problems my audit of the live page shows:

- **The catalogue cannot be searched.** Every title lives in the page markup, so finding a book means reading the page, and adding one means editing HTML by hand.
- **There is no "Notify me" path.** A customer who wants an out-of-stock title has no way to leave a request, so the shop loses the sale and the contact.
- **The page fails three technical checks.** Accessibility 97 because there is no `<main>` landmark, Best Practices 96 because a missing favicon logs a 404 in the console, and SEO 90 because there is no meta description.

## 2. Lighthouse audit

Mobile Lighthouse run on the live page, 1 January 2027:

[Lighthouse scores](images/lighthouse-before.png)

| Category | Score | Top finding | Fix |
| --- | --- | --- | --- |
| Performance | 94 | No failing audits in this run | Keep it that way as cover images are added: compress, size correctly, lazy-load |
| Accessibility | 97 | Document does not have a main landmark | Wrap the primary content in one `<main>` element |
| Best Practices | 96 | Browser errors logged to console: `/favicon.ico` 404 | Add a favicon link in `<head>` or a real `favicon.ico` at the site root |
| SEO | 90 | Document does not have a meta description | Add a page-specific `<meta name="description">` |

## 3. Goals

1. **Performance stays 90+ on mobile** with 20 real cover images on the page.
2. **Accessibility reaches 100**: a main landmark, alt text on every cover, and body text at WCAG AA contrast.
3. **SEO reaches 100**: every page has its own title and meta description.

## 4. Proposed pages and features

- **Home**: what the shop is, a few featured titles, one clear way into the catalogue.
- **Catalogue**: search by title or author, and filter by language and availability.
- **Book page**: cover, author, price, availability, and a "Notify me" button when it is out of stock.
- **About** and **Contact**.
- **Notify me**: stores an email against a title and confirms to the customer.

**Static or full-stack.** The home, About, Contact and catalogue pages should stay static: they are content that rarely changes, they load fast, and GitHub Pages hosts them for free. The catalogue can still be searchable while static by keeping the books in one JSON file and filtering it in the browser with JavaScript. **Notify me is the one part that needs a backend**, because a request has to be stored somewhere and read by the owner; that is a small API and a database, not a rebuild of the whole site.

## 5. Tools

HTML, CSS and JavaScript in VS Code; Git and GitHub for version control and review; GitHub Pages for hosting; one JSON file as the catalogue source; for Notify me a small hosted API and database (for example Supabase) rather than a server we run ourselves; Lighthouse for the audit.

## 6. Plan

- **Phase 1 (week 1)** — fix the three audit findings, clean up the markup, and get Accessibility, Best Practices and SEO to 100. Nothing new ships; the existing page becomes correct.
- **Phase 2 (week 2)** — move the books into a JSON file and build client-side search and filters on the catalogue page.
- **Phase 3 (week 3)** — add the Notify me form with its API and database, plus a confirmation message, and re-run the audit to confirm Performance is still 90+.

## 7. How we work

Every change starts on its own branch (`feat/catalogue-search`, `docs/overhaul-proposal`), never on `main`. Work is pushed and opened as a pull request; at least one other developer reviews it and leaves a comment, the author pushes a fix commit to the same branch, and the reviewer merges. `main` stays deployable at all times because GitHub Pages publishe

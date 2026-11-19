# Contribution Guidelines

Thanks for helping keep this list accurate. Please read the points below before opening a pull request.

## What belongs here

- Resources for the digital SAT that are free, or that have a free tier. The description must say exactly what is free.
- Official College Board resources go in the Official section. Everything else goes in the section where its free part is most useful.
- A resource must work today. Check that the link loads and that the claim in your description matches what the page shows. Do not rely on a company's marketing copy elsewhere.
- Paid-only products, discount codes, affiliate links and referral links are not accepted.
- Entries from the maintainer's own site, 1600.now, follow the same rules, with at most one entry per section.

## Adding an entry

1. Add one line to the end of the right section in `README.md`, in this format:

   ```
   - [Name](https://example.com/) - Short factual description.
   ```

2. Start the description with a capital letter, end it with a period, and do not repeat the name in it.
3. Keep it factual: what the resource is, what is free, and whether an account is needed. Avoid words such as best, ultimate or complete.
4. Do not use emoji. Write numbers only when the resource's own page shows them, and include them only if they help a student choose.
5. Name the page where you verified the claims in your pull request description, with the date you checked it.
6. Use one pull request per entry or per correction.

## Fixing or removing an entry

Open a pull request when a link breaks, a free tier changes, a price rises or a resource stops being maintained. State what changed and link the page that shows it. Entries that become paid-only or stop working are removed.

## Checking your change

Run [awesome-lint](https://github.com/sindresorhus/awesome-lint) from the repository folder and fix what it reports:

```
npx awesome-lint
```

Pull request titles use the form `Add Name` or `Update Name`. Commit messages are short and say what changed.

# Localisation check

Finds language versions of a website that have fallen behind. When the English
page gets a new headline and the French and German pages still show the old one,
the team struggles to keep translations up to date: a **localisation inconsistency**.

Python 3.9+, standard library only. Built with AI help (Claude).

## How it works, in plain words

1. **Read the site's page list.** Most websites publish a sitemap: a list of every page
   with the date it last changed. The script reads all of it.
2. **Pair each page with its translations.** If the sitemap says which pages are
   translations of each other, it uses that. Otherwise it matches addresses that only
   differ in the language part: `/pricing`, `/de/pricing`, `/fr/pricing`.
3. **Compare the dates.** If the main page changed more than 30 days after its
   translation, the translation is "behind". Pages with no translation are counted too.
4. **List examples to check by eye.** Dates can change without the text changing (a
   bulk re-publish, for example). So open the main page and the older translation side
   by side. Only a real difference, such as a new headline in one language and the old
   one in another, makes it a signal.

## Run

```bash
python3 localisation_check.py company.com
python3 localisation_check.py company.com --days 60 --main en
python3 localisation_check.py --selftest
```

`--main` sets the language to compare against (default: the one with most pages).
`--days` sets how far behind a translation must be (default 30).

## Example output (real run)

```
Main language: default (53081 pages). Translation counts as behind when 30+ days older.

language,pages,no_match_found,behind_main
ja,3325,49759,0

Verdict: translations look in step.
```

When translations are behind, it lists up to 10 page pairs to open, oldest gap first:

```
- 377 days: https://company.com/solutions/pharma/ (2026-12-02)
  https://company.com/fr/solutions/pharma/ (2025-11-20)
```

## Limits

- It needs a readable sitemap with dates.
- Translated addresses (`/de/preise` for `/pricing`) can't be matched without
  translation links in the sitemap, so `no_match_found` is a hint, not proof.
- A date is not the content. Always confirm by comparing the pages.

# Product Management Career Ladders

Standalone HTML snapshot of [Product Management Career Ladders](https://docs.google.com/spreadsheets/d/1F1Y3YtjsvAJUZMqS-rK0LGQGg7eHYubq9KqedPwLCDE/htmlview) by Lenny Rachitsky.

This public GitHub Pages site serves the snapshot as a rendered web page (no sign-in required).

- Live site: https://agent137ai.github.io/pm-career-ladders/
- Source spreadsheet: https://docs.google.com/spreadsheets/d/1F1Y3YtjsvAJUZMqS-rK0LGQGg7eHYubq9KqedPwLCDE/htmlview
- Newsletter write-up: https://www.lennysnewsletter.com/p/product-management-career-ladders

The Level column (L3–L13) in the snapshot is a reading aid inferred from the sheet’s own markers such as “[No L3]”; it is not a column in the original file.

## Taking this down

Delete the GitHub Pages site or the repository:

```bash
gh api -X DELETE repos/Agent137AI/pm-career-ladders/pages
# or, to remove the repo entirely:
gh repo delete Agent137AI/pm-career-ladders --yes
```

You can also disable Pages in the repo’s Settings → Pages.

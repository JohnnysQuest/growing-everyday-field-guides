# SEO audit and repair kit

In this example, someone wants to reserve a place in a bookbinding class. The “Reserve a bench” link leads to a missing page. Can the editor reproduce the failure from your ticket and tell when the repair is complete?

1. Read [the bookbinding page](site/workshops/bookbinding/index.html) as source. Find the link destination and compare it with rows E03 and E06 in [the page inventory](evidence.csv).
2. Fill a copy of the [blank ticket](blank-ticket.csv). Record the affected path, what you observed, who can confirm the intended destination, and the test you will run after the repair.
3. Look for two more issues on the workshop pages. Check search instructions against the intended audience and compare the titles shown in browser tabs.

<details>
<summary>Check your repair tickets</summary>

Compare your ticket with row 01 of [the completed repair list](repairs.csv). A successful page load proves the visitor can reach booking. Completing a reservation requires a separate test.

The bookbinding page tells search engines to leave it out. Both classes use the same title. Give each class its own title, remove the unintended exclusion and keep the archive and privacy exclusions.

</details>

## Check the repairs offline

With Python 3, run this command from the repository root. It checks the seven supplied pages, repairs a temporary copy, then verifies the three findings are resolved and both intentional exclusions survive.

```sh
python3 seo-audit/check.py --retest
```

For an actual site, verify redirects and the final response in a browser. Inspect HTTP headers as well as the rendered page before closing an indexing ticket. This exercise records what the sample files contain. Search indexing and rankings require separate evidence.

---
description: The people doing the work on a GitHub repository, strongest first, with Vamo.
argument-hint: owner/repo [place or other limits]
---

# Who builds a repository

Find the people doing the work on `$ARGUMENTS` with Vamo. Use the Vamo `search` MCP tool if your
tool list has it, or `POST /v2/developers/search` with the same body. The `vamo-search` skill in
this plugin has the full method.

1. Take `<owner>/<repo>` from the arguments (strip `https://github.com/`). If none was given, ask
   for one.
2. Make one search call:
   ```json
   {"repos":{"names":["<owner>/<repo>"],"role":"contributor"},"filters":["And",[["is_bot","Eq",false],["is_org_account","Eq",false]]],"sort":"devrank"}
   ```
   Any place, company or language in the arguments is one more filter in the `And`, for example
   `["location_ids","ContainsAny",{"place":["<place>"]}]`.
3. For people who worked alongside the team rather than on the repository itself, add `"hops":2`
   to `repos`.
4. Show each person on one line: login, name, title and company, location, devRank, and the
   contribution that put them on the list. Say in plain words why each one fits.
5. Offer next steps: `/vamo:find` to widen the search, `similar` for more people like one of them,
   `enrich` for a profile or contact details.

If the tool asks you to sign in, follow its link, then make the same call again.

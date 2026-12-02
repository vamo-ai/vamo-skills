---
description: One Vamo developer search from a plain-words ask (the work, a place, a company, a school, languages).
argument-hint: what you are looking for, in plain words
---

# Find engineers from a plain-words ask

Turn `$ARGUMENTS` into one Vamo search. Use the Vamo `search` MCP tool if your tool list has it, or
`POST /v2/developers/search` with the same body. For a job description or a broad topic, follow
the `vamo-search` skill in this plugin instead.

1. Split the ask in two:
   - **Facts are filters**: place (`location_ids` with `{"place":[...]}`), employer now
     (`current_company_ids`), employer ever (`former_company_ids`), school (`school_ids`),
     languages (`person_languages`), graduation (`graduation_year`).
   - **The work is a ranking lane**, one short phrase with no places or companies in it:
     `"rank_by":["v","ANN",["Embed","<the work>"]]`.
2. Always add `["is_bot","Eq",false]` and `["is_org_account","Eq",false]`, combined with
   `["And",[...]]`.
3. No work phrase? Use `"sort":"devrank"` for the strongest people.
4. Example, "Rust async people in <place>":
   ```json
   {"rank_by":["v","ANN",["Embed","Rust async networking and systems programming"]],"filters":["And",[["location_ids","ContainsAny",{"place":["<place>"]}],["is_bot","Eq",false],["is_org_account","Eq",false]]],"rerank":"clef"}
   ```
5. Show each person on one line with why they match, naming the repository or role.
6. A weak result means a different angle, not an explanation: another phrase, a repository
   (`/vamo:builders`), a wider place, or `similar` on the best person so far.

If the tool asks you to sign in, follow its link, then make the same call again.

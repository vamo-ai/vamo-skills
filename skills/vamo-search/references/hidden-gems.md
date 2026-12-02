# Hidden gems

A hidden gem is two things at once:

1. **Strong proof of work.** Real code other people use: merged work in widely used repositories,
   steady recent activity, a high devRank.
2. **A weak public signal.** Nothing a recruiter scanning LinkedIn would catch: no profile, a stale
   or odd one, a junior or unrelated title, little reach.

Every search below pairs one filter for (1) with one for (2). Asking for only one half does not
work (see "What does not work").

The calls go to the Vamo `search`, `similar` and `enrich` MCP tools, or to the same bodies on
`POST /v2/developers/search`, `POST /v2/developers/similar` and `/v2/developers/enrich`.
`SKILL.md` in this skill covers the request format, and `https://api.vamotalent.ai/openapi.json` wins
where they disagree. If a tool asks you to sign in, follow its link, then make the same call again.

## The rules that make it work

- **Always cap reach.** Add `["followers","Lte",300]` (150 for a stricter cut) and
  `["devrank","Lte",96]`. Without it every lane fills with famous people, because famous people
  also skip LinkedIn and carry odd titles.
- **Always add a work lane.** `"rank_by":["v","ANN",["Embed","<the work in one short phrase>"]]`,
  so each person comes back with the repository that makes them a fit. Without it the reason reads
  "works on a repository" or names a toy project.
- **Strength floor.** `["devrank","Gte",75]` to `80`, plus one of
  `["contributed_stars_max","Gte",1000]` (merged into a widely used project) or
  `["owned_stars_max","Gte",300]` (built something people use).
- **Still active.** `["active_months_3","Gte",2]` or `["active_months_12","Gte",6]`.
- **No noise.** `["is_bot","Eq",false]` and `["is_org_account","Eq",false]`. For early career add
  `["coursework_score","Lte",0.5]`. For builders add `["copy_score","Lte",0.3]` and
  `["tutorial_score","Lte",0.3]`.
- Add the ask's own facts (place, languages) to every lane.

## The lanes

Use one lane for a focused ask, or fuse several in one call (next section). Replace the place,
languages and work phrase with the ask's.

**A. Understated title, early career (the strongest lane).** Junior or intern titles with senior
code. The graduation floor keeps it honest: without it, about half the lane is bad title data (an
undated old internship read as the current job, empty titles, senior titles read as junior).

```json
["And",[["title_level","In",["intern","junior"]],["graduation_year","Gte",<five years back>],["title_function","NotIn",["founder","exec","academia"]],["devrank","Gte",82],["followers","Lte",300],["active_months_3","Gte",2],["location_ids","ContainsAny",{"place":["<place>"]}],["is_bot","Eq",false],["is_org_account","Eq",false]]]
```

`Gte` on graduation also drops people with no graduation year, which is what you want here. Widen
to `["intern","junior","mid"]` when the pool is thin. Leave `title_confidence` out: it does not
clean this lane.

Never run this lane without the graduation floor, and never invert it to look for older people with
junior titles. That returns mostly bad data: LinkedIn profiles linked to the wrong person, senior
titles read as junior, and long-abandoned profiles. Strong veterans with stale profiles are real
gems, but find them through the other lanes and confirm them in the judgement pass.

**B. Title in another field.** Analysts, QA, support, solutions, product, design and students whose
code says engineer.

```json
["And",[["title_function","In",["data_analyst","qa","customer_eng","solutions","program_mgmt","product","design","student"]],["devrank","Gte",75],["devrank","Lte",96],["followers","Lte",200],["contributed_stars_max","Gte",1000],["active_months_12","Gte",6],["is_bot","Eq",false],["is_org_account","Eq",false]]]
```

Leave `academia` out unless the ask wants researchers: it fills with professors.

**C. No LinkedIn.** Invisible to every LinkedIn-based tool.

```json
["And",[["has_linkedin","Eq",false],["followers","Lte",150],["devrank","Gte",70],["contributed_stars_max","Gte",2000],["active_months_12","Gte",8],["is_bot","Eq",false],["is_org_account","Eq",false]]]
```

**D. Open to work.** A narrowing filter, not a lane on its own: always pair it with a work lane.

```json
["And",[["open_to_work","Eq",true],["devrank","Gte",80],["followers","Lte",500],["contributed_stars_max","Gte",500],["active_months_3","Gte",2],["is_bot","Eq",false],["is_org_account","Eq",false]]]
```

**E. Early career, already serious.** Recent graduates building real things.

```json
["And",[["graduation_year","Gte",<three years back>],["devrank","Gte",75],["followers","Lte",300],["active_months_3","Gte",2],["coursework_score","Lte",0.5],["is_bot","Eq",false],["is_org_account","Eq",false]]]
```

Use `career_start_year` (`Gte` four years back) when graduation is unknown. Add `"rerank":"clef"`
and an `ask` such as "early-career engineers already building serious <work>".

**F. Founder-shaped.** Early career, shipping their own projects that people use. Many already run
a company. Say so: they are rarely hireable, but they are who an investor or a founding-team search
wants.

```json
["And",[["career_start_year","Gte",<six years back>],["owned_stars_max","Gte",300],["devrank","Gte",75],["followers","Lte",400],["active_months_3","Gte",2],["copy_score","Lte",0.3],["tutorial_score","Lte",0.3],["is_bot","Eq",false],["is_org_account","Eq",false]]]
```

## One call for a real role: fuse the lanes

For "hidden gems for <role>", send `queries` with two to four lanes, each with the role's facts and
the same work `rank_by`, then rerank once:

```json
{
  "queries": [
    {"filters": ["And",[["title_level","In",["intern","junior","mid"]],["devrank","Gte",80],["followers","Lte",300],["person_languages","ContainsAny",["rust:strong","rust:primary"]],["location_ids","ContainsAny",{"place":["<place>"]}],["is_bot","Eq",false],["is_org_account","Eq",false]]],
     "rank_by": ["v","ANN",["Embed","Rust systems programming, databases and distributed infrastructure"]], "limit": 30},
    {"filters": ["And",[["has_linkedin","Eq",false],["devrank","Gte",75],["followers","Lte",200],["contributed_stars_max","Gte",1000],["person_languages","ContainsAny",["rust:strong","rust:primary"]],["location_ids","ContainsAny",{"place":["<place>"]}],["is_bot","Eq",false],["is_org_account","Eq",false]]],
     "rank_by": ["v","ANN",["Embed","Rust systems programming, databases and distributed infrastructure"]], "limit": 30},
    {"filters": ["And",[["open_to_work","Eq",true],["devrank","Gte",75],["followers","Lte",500],["person_languages","ContainsAny",["rust:strong","rust:primary"]],["location_ids","ContainsAny",{"place":["<place>"]}],["is_bot","Eq",false],["is_org_account","Eq",false]]],
     "rank_by": ["v","ANN",["Embed","Rust systems programming, databases and distributed infrastructure"]], "limit": 30}
  ],
  "rerank": "clef",
  "ask": "hidden-gem Rust infrastructure engineers: strong code, but junior or odd titles, no LinkedIn, or open to work",
  "limit": 25
}
```

Ask for more than you will show (25 to 40), because the next step removes people.

## The judgement pass (every time)

The search finds strong people with weak signals. You still decide who is actually hidden.

1. **At most two per employer.** Fused lanes clump, and one company's whole team can fill the page.
   Keep the two strongest and mention the company once.
2. **Push down anyone already visible.** A current role at a top AI lab, a well-known startup, staff
   or above at a large tech company, or founder of a funded company: strong, not hidden. Keep them
   out of the top unless the ask says otherwise.
3. **Drop professors and tenured academics** unless the ask is for researchers.
4. **Check the title before you pitch it.** A weak title is the whole pitch, so it must be true.
   Title and level are read from profiles and are often wrong; the dated role history is what to
   trust. Run the search with `"detail":"full"` (each result carries `recent_roles` with start and
   end years), or `enrich` at depth `enriched` on the people you are about to present. Then sort
   each person into one of these:
   - **Wrong person (check this first).** The LinkedIn profile belongs to someone else: the first
     name in the LinkedIn slug differs from the GitHub name, or the profile contradicts the code
     outright (another country, a field unrelated to years of published work). Present them on
     their GitHub work alone, never with the LinkedIn title, school or history, and say their
     LinkedIn could not be confirmed.
   - **Confirmed.** The current role has a start year, the timeline fits (a recent graduate in an
     internship or first job), and the code fits the story. Present them.
   - **Stale profile.** The current role has no start year, or the timeline contradicts it (an
     intern title on someone who graduated ten or more years ago). Probably the right person on an
     abandoned profile. Look for where they really work: work email domains from `enrich`, the
     company on their GitHub profile, recent repositories under a company organization. Present
     them only with that evidence, as "LinkedIn is years out of date; their recent work points to
     <company>".
   - **Misread level.** The title says senior, head, director, founder, CTO or principal but was
     read as junior, or past roles are senior engineering at a known company. Not hidden. Drop
     them, or move them out of the gems list.
   - **No data.** An empty title and no dated roles. Drop them unless the code alone makes the
     case, and then say the profile has nothing on it.

   Never present a title you have not checked against the dated history.
5. Run `similar` with `"intent":"same"` on your best one or two finds, with the same reach cap and
   place filters, to find more of the same kind.

## How to present each person

One short block each:

- **Who and where:** name, login, place.
- **Why they are hidden:** the weak signal in plain words: "LinkedIn still lists a retail job", "no
  LinkedIn at all", "junior title", "open to work", "two years out of school".
- **Why they are strong:** the repository from the result line and what their work there shows.
  Name the project, never just a score.
- **What to check in the first conversation:** one line, for example their current employer when
  the profile looks stale.

Lead with the gems that best fit the role, not the highest devRank.

## What does not work

- **No LinkedIn and sort by devRank, with no reach cap:** returns the most famous engineers there
  are.
- **Odd titles with no reach cap:** returns educators, well-known authors and maintainers with joke
  or old titles.
- **Open to work alone:** real people, but no reason they fit.
- **Owned stars alone:** finds popular personal repositories, including tutorials and copies. Keep
  the copy and tutorial filters on.
- `linkedin_link_confidence` as a filter returned nothing in testing. Do not rely on it.

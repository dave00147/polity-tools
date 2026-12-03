# CLC opportunity search through CLC's data service

Use this only if you can run JavaScript in a CLC page. Otherwise use the search page. The search page renders slowly; this route returns the same openings as data.

1. Open a light CLC page such as https://clc.pcusa.org/faqs. The header should show the clerk's name and presbytery. If it says "Sign Up", open https://clc.pcusa.org/opportunity-search once, then return.
2. The page keeps the clerk's sign-in in `localStorage.token`, a JSON object with `access_token`. Send it as `Authorization: Bearer <access_token>` to `https://api.clc.pcusa.org/api/...`. **Never print, copy or show the token.**
3. Search with `POST https://api.clc.pcusa.org/api/opportunitysearchquery/`, sending the fields as **FormData**. A JSON body fails. Send every field. Numeric filters default to `'0'`; an empty string fails.

```js
const fd = new FormData();
const v = { positionTypes: '36', experienceLevel: '0', congregationSize: '0', communityType: '0',
  minExpectedSalary: '0', employmentType: '0', housingType: '0', organization: '', church: '',
  city: '', states: '', presbytery: '', intercultural: '', pageNumber: '1', sortMDPs: '' };
for (const k in v) fd.append(k, v[k]);
const r = await fetch('https://api.clc.pcusa.org/api/opportunitysearchquery/', {
  method: 'POST', headers: { Authorization: 'Bearer ' + JSON.parse(localStorage.token).access_token }, body: fd });
const j = await r.json();   // { options: [...], totalPages, totalResults }
```

`positionTypes` and `states` take comma-separated lists. Each option has id, positionTitle, positionType, employmentType, organizationName, presbytery, city, state, minimumExpectedSalary, released, deadline and openTo.

4. Details: `GET /api/mdp/<id>/details/` and `GET /api/viewmdp/<id>/`. Search the text for remote, virtual, hybrid, reside, "live within" and hours.
5. Lookup lists (GET): positiontypelist, employmenttypes (1 full-time, 2 part-time, 3 either, 4 bi-vocational), states, presbytery, experiencelevels, housingtypes, communitytypes, congregationsize.

Position type IDs seen in 2026:

| ID | Position |
|---|---|
| 36 | Stated Clerk (Presbytery) |
| 50 | Synod Stated Clerk |
| 32 | General Presbyter / Executive Presbyter / Presbytery Leader |
| 37 | Synod Executive |
| 33 | Mid Council Program Staff |
| 28 | Executive Director |
| 6 | Administrator |
| 45 | Transitional / Interim |
| 22 | Solo Pastor (installed) |
| 23 | Solo Pastor (temporary) |
| 13 | Co-Pastor |
| 44 | Chaplain |

Check the list with positiontypelist if a search comes back empty.

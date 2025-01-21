### Attendees
* 

### Goals

* modern vs classic ARKs, .suffixes

### Discussion items

| Item | Owner |
|:--|:--|
| Announcements | all |

| Item | Owner |
|:--|:--|
| Any news items we should blog about? Any calls for papers, submission deadlines, <br>upcoming meetings we should note? See Calendar of Events ([ARKA-Calendar](https://github.com/arks-org/arks.github.io/wiki/ARKA-Calendar)). | all |

| Item | Owner |
|:--|:--|
| issues updates | all |

* bulk NAAN trial (John)
Notes from Dec 2024 NAAN meeting 
```
* jk: have been working for a few months now, experimenting with bulk updates for LA Referencia; we reserve for them a block of N candidate NAANs, and they send us back N correctly formatted NAAN records
* ab: at ROR we ask people to give us bulk assignments via a CSV file
* bm: a CSV file sounds easier all around; I could supply a template form
* ab: we could give people a template form to download
* jk: that would save us the extra step of reserving candidate NAANs in advance and save them from having to get all the formatting correct
* ACTION: bm and ab will supply example templates
* jm: would the spreadsheet  come in to the group? or to the primary curator?
* ab: on duty curators could review incoming spreadsheets
* jk: we could start conservative via known representative individuals, eg, LA Referencia
* ab: that's exactly what we do with RORs, and we don't pre-populate sheets with candidate naans
* jk: that saves a pre-assignment step
```
* BnF ARK resolver status (Bertrand)
* n2t stats as possibility (Dave)
* NAAN request form processing (Dave)

| Item | Owner |
|:--|:--|
| New spec with .well-known (discussed 2023.05.09 and 2024.11.12) | John |

* https://datatracker.ietf.org/doc/draft-kunze-ark/
* [diffs here](https://github.com/arks-org/arkspec/commit/905e56672488d41c33091143c19caaca241396c8)
* no news yet from RFC Editor, trying to set up discussion with Mark Nottingham

| Item | Owner |
|:--|:--|
| proposed stakeholder sign off approving new form ARKs (ark: vs ark:/) | all |

Problem: All the ARKA website documentation uses classic (old) form ARKs, but for years the spec has been using the modern form. Many brand new implementations are publishing the old form. To reduce confusion and reconcile this inconsistency, how about we ask priority stakeholders to agree with the reconciliation?

_Unless your implementation accepts ARKs in both classic form (ark:/12345/...) and modern form (ark:12345/...), your published ARKs may be at risk of appearing to break. In other words, just because you publish ARKs in one form, doesn't mean you're not at risk for them coming back to you in the other form. Out in the wild, well-meaning aggregators and normalizers may flip your ARKs from classic (ark:/) to modern (ark:), or vice-versa, before other users attempt access with them. (We should ask normalizers to leave modern modern and classic classic.)_ 

_The ARK Alliance proposes to begin converting its documentation in July 2025 (a) to use the modern (ark:NAAN) form and (b) to recommend that implementations publish ARKs in the modern form. As usual, ARKA will continue to strongly recommend that implementors resolve both classic and modern ARK forms in perpetuity._

_We ask you, as an ARK stakeholder, to please indicate that you understand the risk and accept this upcoming change in the documentation published by ARKA._

| When | Stakeholder | Contact | local/global | Notes |
|:--|:--|:--|:--|:--|
| 2018 | N2T.net | Dave V | NA/yes | |
| 2024 | ?FamilySearch.org | Randy W | yes/yes | ?top-level resolver handles both, will adapt other resolvers as needed  |
| 2024 | ?Portico | Karen H | ?no/yes | ?handles few public ARKs |
| 2024 | ?BnF | Bertand C | ?yes/yes | |
| 2024 | ?WACREN | Omo O | yes/yes | |
| 2024 | ?LA Referencia | Lautaro M | yes/yes | |
| 2024 | ?Smithsonian | Rebecca Snyder? | ?yes/yes | |

We don't necessarily expect every resolver to accept both forms (the ideal), but we would like to know if (a) they want more time to make their changes before we update our documentation and (b) if they understand and accept the risks if they only accept one form.

Questions:
1. What other major stakeholders should we prioritize?
2. Should we email a simple form to all contacts in the NAAN registry?
3. How many responses is enough stakeholders before we can we go ahead and modernize our documentation?


| Item | Owner |
|:--|:--|
| shall we tweak the ARK spec to observe '.' variants mainly/only in the last path segment? | all |

Based on this [arks-forum thread](https://groups.google.com/g/arks-forum/c/SqZtJLl2r2Q/m/atX3LkqxAAAJ), some platforms (eg, github) could much more easily do ARK variants if they variants (indicated by '.') only needed to be observed in the final path segment instead of in earlier path segments. Although the variant rule has been in place for over 20 years, should we consider a small change to make it easier?

### Zoom chat
```
```

### New action items

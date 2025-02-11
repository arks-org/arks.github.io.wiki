### Attendees
* 

### Goals

* arks.org and google site search, modern vs classic ARKs, .suffixes

### Discussion items

| Item | Owner |
|:--|:--|
| Announcements | all |

* ARKs for Wordpress sites? (similar to ARKs for Github Pates sites)
* Africa PID Alliance (APA) endorsement
* proposed default ARK metadata schema to match DataCite?

| Item | Owner |
|:--|:--|
| Any news items we should blog about? Any calls for papers, submission deadlines, <br>upcoming meetings we should note? See Calendar of Events ([ARKA-Calendar](https://github.com/arks-org/arks.github.io/wiki/ARKA-Calendar)). | all |

| Item | Owner |
|:--|:--|
| issues updates | all |

- [ ] rm, dv, cm to draft proposed common json format as possible best practice
- [x] Bertrand Caron reports that ark.bnf.fr resolver should be good with https (ok to revert homepage image link)

| Item | Owner |
|:--|:--|
| .suffixes follow up | John |

* Current spec doesn't look quite right; final step of normalization too harsh?
```
     8.  Structural characters (slash and period) are normalized: initial
         and final occurrences are removed, and two structural characters
         in a row (e.g., // or ./) are replaced by the first character,
         iterating until each occurrence has at least one non-structural
         character on either side.

     9.  If there are any components with a period on the left and a slash
         on the right, either the component and the preceding period must
         be moved to the end of the Name part or the ARK must be thrown
         out as malformed.
```

| Item | Owner |
|:--|:--|
| google site search of arks.org | John |

* whereas site search via bing.com and duckduckgo.com do ok with, eg, "shoulder site:arks.org", it's useless to search for ARK documentation via google.com
* how to restore site search via google?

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

* problem explained, no real time for discussion; to be continued

| Item | Owner |
|:--|:--|
| implementation ARK testing options | all |


### Zoom chat
```
```

### New action items

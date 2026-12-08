### Attendees

* Curtis, Julien, Karen, Randy, John

### Goals

* ARK formal grammar, suffixes, rate-my-ARK tool?

### Discussion items

| Item | Owner |
|:--|:--|
| Announcements? Any news items we should blog about? Any calls for papers, submission deadlines, <br>upcoming meetings we should note? See Calendar of Events ([ARKA-Calendar](https://github.com/arks-org/arks.github.io/wiki/ARKA-Calendar)). | all |

* CfP: Open Repositories in Brazil, deadline Jan 7; dARK will have a co-located meeting, where we will present OJS Dataverse and Dspace plugins

| Item | Owner |
|:--|:--|
| created [arks-org GitHub organizational profile](https://github.com/arks-org) | |

* link to this from main website Github footer icon; what other useful links to collect here?
* jk: arks-org GH organization is now a useful listing of the many (7) repos supporting ARK infrastructure; so many I have a hard time keeping track; arks.org GH footer link can then bring you to all of these
* kh: good idea to collect them in one list of links

| Item | Owner |
|:--|:--|
| * opening up zulipchat to public | |

* ok to add some of you as Admins to help deal with spam? can re-assess as needed
* jk: Dataverse (Zulip) has had very few problems in years of being open
* jr: same with IIIF (Slack)
* all: ok to open zulipchat to public
* all: ok to increased privileges to deal with spam or conduct violations

| Item | Owner |
|:--|:--|
| new WG co-chair still needed | |

* Tech WG co-chair duties are extremely light; maybe one email (to cancel a meeting) in 3 years
* unresolved still

| Item | Owner |
|:--|:--|
| ARK spec [user contributed grammar](https://github.com/arks-org/arkspec/issues/6) | |

* from last time: grammar could live in a repo outside the spec
* question: could this turn into an online tool? ("rate-my-ARK")
* Randy's comments and analysis on that issue:

_The above grammar is missing support for ":" in the ark name (used heavily by FamilySearch) and for "-" (supposed to be treated as "insignificant" and removed during normalization for comparison, but is allowed and also used heavily by FamilySearch). It also allows variants before continued paths. Here is an updated grammar that hopefully fixes those issues. It also supports a full URL, including the hostname and optional query parameters, such as https://www.familysearch.org/ark:/61903/1:1:Q2MQ-SLNZ?lang=en_

Discussion:
* rw: I used Claude to generate parsers in java, javascript, and python
* jk: the arkspec repo seems a natural place to locate this
* cm: maybe put some distance between the spec and grammar
* jk: being in a separate file helps, and we can remind people by using non-normative language to describe it
* ACTION rw: will make a parsers folder, update readmeplus, and do a PR

| Item | Owner |
|:--|:--|
| ARK suffixes (variants) colliding with "suffix passthrough" (any sort of "tail") | |

* from [email of Nov 30](https://groups.google.com/g/arks-forum/c/Pbf8K5xHnH8) (thank you Randy for your reply)
* do we need another term for "suffix passthrough"?
* rw: at FS we have both notions
* jk: suffix passthrough could be renamed, maybe "tail passthrough"
* rw: this should be clarified
* jk: also a tie-in to notion of making dots/periods special only in the final ARK component; and that recipient-modified URLs, such as dropping the final component, do not require that the new final component obey the dot/suffix convention
* jk: does FS support ?info ?
* rw: no, but ?info could return json for everything* this needs further discussion

| Item | Owner |
|:--|:--|
| ARK tools and vendors: publicizing, vetting, etc | |

Should we list vendors (without endorsing)?
* WP plugin released (classic ARKs)
* OBRA implementing ARKs with Dataverse
* DataCite?
* should we list vendors (Axiell, LibNova, ...) on our site?
* jr: vendors could be linked on separate wiki or arks.org, but it should be kept up-to-date

### Zoom chat
```
2026-12-08 08:05:45 From Curtis Mirci to Everyone:
	My slides from the last presentation: https://docs.google.com/presentation/d/1dnDHeba64li404JY8hC4OiIIJ8wTWFAT0zyzYwc4j7g/edit?slide=id.h632b0df539465a86_6_116#slide=id.h632b0df539465a86_6_116
2026-12-08 08:33:14 From Karen Hanson to Everyone:
	I need to go to another meeting... I do think this is a nice toolkit and useful. Not sure where it belongs... maybe arkspec.
```

### Action items
- [x] rw: will try to validate the grammar
- [ ] rw: will make a parsers folder, update readmeplus, and do a PR
- [ ] jk: contact vendors to see if they want to be listed
- [ ] jk: open zulipchat to public
- [ ] jk: add privileges for WG members
- [ ] usable for shared-NAAN shoulders? add as roadmap issue
- [ ] reach out to existing shared-NAAN users for feedback on "connate ARKs"
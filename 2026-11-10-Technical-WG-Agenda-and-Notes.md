### Attendees

* Lautaro, Curtis, Karen, Randy, John

### Goals

* ARK formal grammar, new co-chair, dARK status

### Discussion items

| Item | Owner |
|:--|:--|
| Announcements? Any news items we should blog about? Any calls for papers, submission deadlines, <br>upcoming meetings we should note? See Calendar of Events ([ARKA-Calendar](https://github.com/arks-org/arks.github.io/wiki/ARKA-Calendar)). | all |

* November 12 at 0800 Los Angeles time for next ARK Community Call. Registration is required: https://unt.zoom.us/meeting/register/JHt9QxHqSGO5TmghA3fnug
* Adam Buttrick has left CDL for DataCite
* ARK presentations at PIDFest
* lm: Open Repositories in Brazil, deadline Jan 7; dARK will have a co-located meeting, where we will present OJS Dataverse and Dspace plugins

| Item | Owner |
|:--|:--|
| new WG co-chair needed | |

* Dave Vieglais stepping down

| Item | Owner |
|:--|:--|
| [new draft of the ARK spec](https://datatracker.ietf.org/doc/draft-kunze-ark/) (minor tweaks) | |

It consists of minor updates to wording to be more consistent about modern ARKs, talks about the relationship between ARKs and permalinks, fixes some dangling hyphens, and updates the github workflow/scaffolding. Here are the [diffs](https://author-tools.ietf.org/iddiff?url1=draft-kunze-ark-43&url2=draft-kunze-ark-44&difftype=--hwdiff).

| Item | Owner |
|:--|:--|
| ARK spec [user contributed grammar](https://github.com/arks-org/arkspec/issues/6) | |

```
ark = ark-label-part naan "/" name-part
ark-label-part = "ark:" ["/"]
name-part = [shoulder] blade
blade = name-component [qualifiers]
name-component = 1*(character-or-pct-encoded)
naan = 1*(DIGIT / beta)
beta = "b" / "c" / "d" / "f" / "g" / "h" / "j" / "k" / "m" / "n" / "p" / "q" / "r" / "s" / "t" / "v" / "w" / "x" / "z"
  ; must be lowercase in normalized form
shoulder = name-component
qualifiers = 1*qualifier
qualifier = component-path [variant-path] / variant-path
component-path = "/" name-component
variant-path = "." name-component
character-or-pct-encoded = non-reserved / pct-encoded
non-reserved = ALPHA / DIGIT / "=" / "~" / "*" / "+" / "@" / "_" / "$"
pct-encoded = "%" HEXDIG HEXDIG
```

* jk: formal grammar helps build parsers, but creates two sources of truth and a parallel maintenance problem
* rw: but it permits AI to create a validator; people can also create an ARK validator; separately we have our own ark library
* jk: maybe we can write/maintain a parser validator of our own
* rw: might not take long to generate independent parsers, especially with AI; but there will be incompatibilities; a regex might work fine too
* jk: maybe we could make the prose normative and the ABNF non-normative?
* rw: no strong opinion
* jk: I think a validation tool or service would be nice
* kh: from the issue description, she was looking for a way to extract parts or do a regex, which is a very specific use case
* cm: do we want to host such software?
* rw: could put out code in various languages; do we have an endpoint?
* jk: just the GH pages site
* rw: could be done by hosting the grammar as a file in a github project
* kh: I like the idea of sample code on the arkspec repo, separate from spec itself
* rw: yes

| Item | Owner |
|:--|:--|
| dARK (dentralized ARK) status | Lautaro |

* lm: LA Referencia -- Latin American open science; looking for secure reliable way to mint PIDs
* lm: using ?info (for normalized metadata) and ?metadata (for original record); we were invited to a Crossref meeting; we think that ARKs can help with mdata storage
* jk: could non-LA Ref. ARKs use metadata the store?
* lm: we can't afford it beyond LA, but others can use our code
* jk: non-commercial license?
* lm: stronger than AGPL because we don't want to create another DOI; we believe strongly in public good
* jk: I like the 2 levels of metadata (normalized and original)

| Item | Owner |
|:--|:--|
| ARK tools and vendors: publicizing, vetting, etc | |

( ran out of time for this topic)
Should we list vendors (without endorsing)?
* WP plugin released (classic ARKs)
* OBRA implementing ARKs with Dataverse
* DataCite?
* should we list vendors (Axiell, LibNova, ...) on our site?

| Item | Owner |
|:--|:--|
| NAAN request form revisions; tech considerations | |

( ran out of time for this topic)
* https://docs.google.com/document/d/1RfU5RIUHyzKJSjQvNNPKMht0vgoCQK-ykNeLo6wsC3Y/edit?usp=sharing
* needing clarity for users and curators
* usable for shared-NAAN shoulders? add as roadmap issue
* test NAANs move to update path? add as roadmap issue
* jk: feel free to comment on the draft changes

### Zoom chat
```
```

### Action items
- [ ] rw: will try to validate the grammar
- [ ] usable for shared-NAAN shoulders? add as roadmap issue
- [ ] test NAANs move to update path? add as roadmap issue
- [ ] reach out to existing shared-NAAN users for feedback on "connate ARKs"
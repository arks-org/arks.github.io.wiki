### Attendees

* 

### Goals

* ARK formal grammar, new co-chair, dARK status

### Discussion items

| Item | Owner |
|:--|:--|
| Announcements? Any news items we should blog about? Any calls for papers, submission deadlines, <br>upcoming meetings we should note? See Calendar of Events ([ARKA-Calendar](https://github.com/arks-org/arks.github.io/wiki/ARKA-Calendar)). | all |

* November 12 at 0800 Los Angeles time for next ARK Community Call. Registration is required: https://unt.zoom.us/meeting/register/JHt9QxHqSGO5TmghA3fnug
* Adam Buttrick has left CDL for DataCite
* ARK presentations at PIDFest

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

* pros and cons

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

| Item | Owner |
|:--|:--|
| dARK (dentralized ARK) status | Lautaro |

*

| Item | Owner |
|:--|:--|
| ARK tools and vendors: publicizing, vetting, etc | |

Should we list vendors (without endorsing)?
* WP plugin released (classic ARKs)
* OBRA implementing ARKs with Dataverse
* DataCite?
* should we list vendors (Axiell, LibNova, ...) on our site?

| Item | Owner |
|:--|:--|
| NAAN request form revisions; tech considerations | |

* https://docs.google.com/document/d/1RfU5RIUHyzKJSjQvNNPKMht0vgoCQK-ykNeLo6wsC3Y/edit?usp=sharing
* needing clarity for users and curators
* usable for shared-NAAN shoulders? add as roadmap issue
* test NAANs move to update path? add as roadmap issue
* jk: feel free to comment on the draft changes

### Zoom chat
```
```

### Action items
- [ ] usable for shared-NAAN shoulders? add as roadmap issue
- [ ] test NAANs move to update path? add as roadmap issue
- [ ] reach out to existing shared-NAAN users for feedback on "connate ARKs"
### Attendees

* 

### Goals

* shoulders and NAANs; NAAN extensions

### Discussion items

| Item | Owner |
|:--|:--|
| Announcements? Any news items we should blog about? Any calls for papers, submission deadlines, <br>upcoming meetings we should note? See Calendar of Events ([ARKA-Calendar](https://github.com/arks-org/arks.github.io/wiki/ARKA-Calendar)). | all |

* November 12 at 0800 Los Angeles time for next ARK Community Call. Registration is required: https://unt.zoom.us/meeting/register/JHt9QxHqSGO5TmghA3fnug
* WP plugin from Josefrank Pernalete (Outreach)

| Item | Owner |
|:--|:--|
| NAAN request form revisions; tech considerations | |

* https://docs.google.com/document/d/1RfU5RIUHyzKJSjQvNNPKMht0vgoCQK-ykNeLo6wsC3Y/edit?usp=sharing
* needing clarity for users and curators
* usable for shared-NAAN shoulders?
* test NAANs move to update path

| Item | Owner |
|:--|:--|
| NAAN extensions draft: backwards compatible fix for clunky shared NAAN shoulders | |

First draft text for ARK spec: https://docs.google.com/document/d/1ZdXtuP9RqwjRleDX2Zo5U3doFO0EomZZOA4YogG-_64/edit?usp=sharing

* Trying out notion of "connate NAANs" (connate ARKs). Connate is an adjective meaning born together, existing from birth (innate or inborn), or closely joined by growth. It also suggests "connote".

Basis for draft follows (from last meeting):
* ARKs are inherently cross-domain, so metadata has to be cross-domain, eg, Dublin Core or Dublin Kernel (who, what, when)
  * Even so, cross-domain metadata is a difficult to prescribe
  * Traditionally, embedding meaning inside the id string (without metadata) has gone very wrong, creating very unstable ids
* But for about 10 years, ARK NAAN/shoulder policy has supported embedded meaning, carefully constrained to be _stable_ inside ARK strings
  * This has been done using shared NAAN shoulders: allowing ARK organizations to reserve shoulders under semantic NAANs (99152, 99166, 99999, 12345)
  * Examples: who owns 99999/fk4 ?  or 99152/h3 ?  or 99166/w6 ?
  * Functionally, these are just like NAANs, but they convey semantics (test, concept, agent)
* So we've had parallel procedure for reserving NAANs and shared NAAN shoulders
  * Clunky to explain to users and difficult for recipients to understand provenance
  * Hard to explain to curators and no backend form processing for shoulders (unlike for NAANs)
  * Broken [Request form](https://docs.google.com/forms/d/10J2VxsaeQG-IpkqZ6wpqAKqt8hYnMSf4bxdL8ktI-to/) (not accepting submissions)
  * Broken [Testing shoulder](https://arks.org/about/testing-arks/) (new n2t doesn't support this)
* Is there a better way to do the broken and clunky shared NAAN shoulders? For example, <br/>
    ark:98765       ARKs under 98765 with undisclosed semantics (as in traditional ARKs) <br/>
    ark:98765c      ARKs under 98765 for concepts <br/>
    ark:98765g      ARKs under 98765 for agents <br/>
    ark:98765x      ARKs under 98765 for tests and experiments <br/>
    ark:98765z      ARKs under 98765 for examples <br/>
  * Backwards compatibility: opt-in with no impact on traditional NAAN uses
  * Backwards compatibility: keep supporting current shared NAAN shoulders but encourage new way

Notes

| Item | Owner |
|:--|:--|
| replica requirements; create recipe/scripts to make setting up a replica simple | |

* 

### Zoom chat
```
```

### Action items
### Attendees

* Julien Raemy, Paul Walk, Curtis Mirci, John Kunze, Randy Wilson

### Goals

* shoulders and NAANs; NAAN extensions

### Discussion items

| Item | Owner |
|:--|:--|
| Announcements? Any news items we should blog about? Any calls for papers, submission deadlines, <br>upcoming meetings we should note? See Calendar of Events ([ARKA-Calendar](https://github.com/arks-org/arks.github.io/wiki/ARKA-Calendar)). | all |

* ARK presentations at SPNHC conference, and upcoming PIDFest
* November 12 at 0800 Los Angeles time for next ARK Community Call. Registration is required: https://unt.zoom.us/meeting/register/JHt9QxHqSGO5TmghA3fnug
* WP plugin from Josefrank Pernalete (Outreach)
* rw: I've dabbled with WP
* jk: anyone with WP plugin expertise, please let me know
* pw: working with REVS institute museum in Florida, which will likely use ARKs

| Item | Owner |
|:--|:--|
| NAAN request form revisions; tech considerations | |

* https://docs.google.com/document/d/1RfU5RIUHyzKJSjQvNNPKMht0vgoCQK-ykNeLo6wsC3Y/edit?usp=sharing
* needing clarity for users and curators
* usable for shared-NAAN shoulders? add as roadmap issue
* test NAANs move to update path? add as roadmap issue
* jk: feel free to comment on the draft changes

| Item | Owner |
|:--|:--|
| NAAN extensions draft: backwards compatible fix for clunky shared NAAN shoulders | |

First draft text for ARK spec: https://docs.google.com/document/d/1ZdXtuP9RqwjRleDX2Zo5U3doFO0EomZZOA4YogG-_64/edit?usp=sharing

Trying out notion of "connate NAANs" (connate ARKs). Connate is an adjective meaning born together, existing from birth (innate or inborn), or closely joined by growth. It also suggests "connote".

* rw: show use cases and need; why would anyone want to use this?
* jk: optimization and efficiency handling bulk ids; takes small bite out of desire for interoperability, normally seen as a pure metadata question, but that can get some relief in the identifier realm (another sense of connate -- pulling up from the metadata world)
* rw: what does a concept ARK return?
* jk: no standard, some don't even resolve at all
* pw: is there any gatekeeping? with the registered shared-NAAN approach, the inconvenience may make compliance more likely; will this make much difference?
* jk: this is trying to take a small bite out of the very large, complex need to add semantics to identifiers and metadata
* pw: improving the semantic web one nibble at a time
* rw: i worry that the more complexity, the harder it is to implement; don't want to break a  long term standard
* jk: I see a strong need for semantics arising from the metadata side, but no way for ARKs to choose one standard, so can some of the need be met on the id side?
* rw: there's an 800-page book on how to cite genealogy, and some of its patterns are being disputed
* cm: have you reached out to the shared NAAN users?
* jk: ACTION reach out to shared NAAN users to ask for their feedback
* pw: (added from post-meeting email Oct 13)
> I wanted to clarify my remarks about John's proposal for "connate NAANs" as described in the meeting notes:

> https://github.com/arks-org/arks.github.io/wiki/2026-10-13-Technical-WG-Agenda-and-Notes

> My question about the extent to which this would rely on community convention was not a criticism - I'm a fan of using community convention in lieu of formal (or enforced) standardisation where viable.

> We established that this would rely on conventions, perhaps mirroring the conventional use of the four "shared NAAN" for vocabulary terms, agents etc.

> My suggestion was, therefore, that we could consider instead adopting conventions for naming shoulders for these four "types" of ARK. There are two apparent weaknesses with this approach:

> 1. Parties minting ARKs will be free to ignore the conventions
> 2. There may be some collision with existing shoulders already in use.

> I suggest that (1) is also an issue for the existing use of the four "shared NAANs", and would also continue to be an issue for the proposed "connate NAANs" approach. So we can remove this as a differentiating issue.

> I also wonder about the extent to which (2) could be mitigated with the use of "unlikely" shoulder naming conventions (I think Randy made a similar point). Some "collision", or non-conventional use, might be be created - but it could (perhaps) be a small number of collisions.

> Of course the advantage of this approach over the proposed "connate NAANs" approach is that the ARK specification is not changed at all, and no software changes would be needed by ARK consumers.

> I am not strongly pushing this idea - I meant only to explore it in the discussion (hampered by hardware/sound issues).

> And I very much like the agreed action of investigating the use of ARKs in the existing four "shared NAANs" before making any kind of decision about this.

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

* waiting on CDL dockerization to finish

### Zoom chat
```
```

### Action items
- [ ] usable for shared-NAAN shoulders? add as roadmap issue
- [ ] test NAANs move to update path? add as roadmap issue
- [ ] reach out to existing shared-NAAN users for feedback on "connate ARKs"
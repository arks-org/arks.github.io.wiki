### Attendees

* Curtis, Karen, Randy, John K

### Goals

* shoulders and NAANs; replication

### Discussion items

| Item | Owner |
|:--|:--|
| Announcements? Any news items we should blog about? Any calls for papers, submission deadlines, <br>upcoming meetings we should note? See Calendar of Events ([ARKA-Calendar](https://github.com/arks-org/arks.github.io/wiki/ARKA-Calendar)). | all |

* Complete: [May 7 Community Call note](https://github.com/arks-org/arks.github.io/wiki/2026-05-07-Open-ARK-Community-Call-Agenda-and-Notes)
* Recent: COAR conference talk
* Upcoming workshop: SPNHC (Society for the Preservation of Naturual History Collections)
* kh: Mellon grant to turn news pilot into a service with NYU; they will get ARKs as a side-effect of our workflows
* cm: trying to figure out why DataCite mdata is different
* jk: save the date: November 12 at 0800 Los Angeles time for next ARK Community Call

| Item | Owner |
|:--|:--|
| Alternate statement: NAAN extensions revisited: backwards compatible fix for clunky shared NAAN shoulders | |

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
* kh, cm: tests and examples are very practical; concepts and agents are fuzzier, may be useful for some; otoh, it doesn't hurt if you don't use them; where they're not used, they won't hurt
* kh: we have ARKs for events and in RMAP we had concepts
* kh: a great example is for pruning away uninteresting pids (eg, you're interested in content, not a billion linked data pids
* jk: that way you don't waste time looking up metadata for a billion ids that might not have metadata, or whose metadata you might not be able to read
* kh: reminds me of places to register ontologies: https://obofoundry.org/ and https://ontobee.org/
* kh: definitely use the 1.5 billion ids use case that lets you optimize processing and not wasting time on ids you wont want to process at all; **that drives it home for me**
* cm: what happens if someone extends a NAAN that is already shared? eg, 99152c ?
* cm: what if someone adds a NAAN terminal to an existing ARK?
* jk: that's discouraged, unless you're ok with multiple ARKs for the same thing or you want to replace your ARKs (both have strong downsides); the NAAN extension letter, once published, is no longer optional
* rw: orgs can do concepts without doing the 'c' or a shoulder; current practice seems a bit backward; could encourage people to do concepts without requiring form submission; one way to encourage that is to leave the form broken!
* rw: agent-ness won't change, but we need to be careful that any future categories reflect immutable properties; FS has persons, records, images; we parse our ARKs internally but with semantics that are not not widely recognizable
* jk: all good
* rw: we did once use "trk" for temporary keys

| Item | Owner |
|:--|:--|
| NAAN extensions revisited: a response to requests for ARK metadata | |

(Notes for this agenda item are in the above item.)
* Many identifier schemes specialize in one kind of data, and they can afford to commit to one kind of metadata
* ARKs are inherently cross-domain, so metadata has to be cross-domain, eg, Dublin Core or Dublin Kernel (who, what, when)
  * Even so, cross-domain metadata is a difficult to prescribe
* Stepping back from metadata, is there any way at all to let providers convey _meaning_ in another way?
  * Traditionally, embedding meaning inside the id string (still no metadata) as gone very wrong, creating very unstable ids
  * But that doesn't mean that there are no ways to convey meaning inside a _stable_ id string
* Hypothesis: carefully constrained NAAN semantic extensions can support stable ARKs that meet some of the longstanding demand for ARK metadata
  * We have already done this for years. In the constrained 5-digit NAAN world, we did this by reserving 4 semantic NAANs (99152, 99166, 99999, 12345). 
  * Providers request an exclusive shoulder under these shared NAANs. What they get is functionally a NAAN, but extended by a few characters.
  * This is long, ugly, requires separate registration and maintenance, and obfuscates the provenance of individual ARK ids.
  * Can we evolve the current semantics-in-ARK-strings functionality into something clearer and cleaner?

With modern ARKs, we have new freedom with NAANs. This is proposal to extend NAANs and simplify common shoulder creation.

     https://docs.google.com/document/d/1JEiGDEuLUx2iJ8dXDCWKlYX6SqieN79i2Y9EgOGW6Ww/edit?tab=t.0

Discussion from May 2026:
* cm: are there good definitions of these object types?
* rw: events as concepts? we do persons, birth records, images, in JEDCOMX we have resource description (person, record, artifact)? we have prefixes (like shoulders, eg, 1....); we wouldn't need these terminal letters
* jk: would you want other letters for durable categories?
* rw: asking an ARK for its for its metadata seems like a good place to expect to learn the semantics; there's a tradeoff
* jk: exactly; tradeoff question: can we optimize for a tiny group of semantics that are durable?
* kh: why did we have reserved NAANs for conveying semantics?
* jk: originally the NAAN was the only hammer we had, short of prescribing a particular metadata set on everyone
* kh: the new approach seems more natural and reasonable, esp for linked data
* cm: is there much call for this?
* jk: yes, pressure to add semantics, and we want to relieve some of that pressure by allowing them some latitude
* rw: not a breaking change; but a general concern is that the more complex it becomes we more difficult for users to adopt and to change
* jk: without a "terminal" letter, recipient won't know what's there unless (a) they do a metadata request and (b) get metadata that they understand; the second part pre-supposes that we first agree on a standardized metadata format (which is a huge obstacle); the convenience of imparting limited semantics inside the ARK string itself could be very powerful, provided we carefully avoid the classic pitfalls, namely, only allos the most durable semantics
* kh: do users already do shoulders like this?
* jk: yes, but the current setup for conveying these semantics are hard to explain and requires ARK orgs to establish and remember a separate identity (shoulder under shared NAAN)
* jk: also hard for ARK recipients to learn and track the assigning organization, requiring them to remember and that org X assigns ARKs under several different NAANs and lexically unrelated shoulders; in the new proposal, all semantics would be conveyed by one NAAN that optionally ends in a letter, and it would discourage people from adding non-durable semantics in their id strings
* rw: it would help me to know that there are real users who want this
* jr: I like the idea but I wonder if we should rather have a separate list (NAAN disjoint namespace extension) so we could describe what c, x or whatever namespace means and easily extend the list. Perhaps this is also something ARK assigners could manage themselves and decide if they want to deploy or not. Because the current shared-NAAN shoulders could also be used.

| Item | Owner |
|:--|:--|
| replica requirements; create recipe/scripts to make setting up a replica simple | |

* No time for this

### Zoom chat
```
```

### Old action items

- [x] convert ARK URI registration to modern ARKs -- turns out not to need conversion (still needs new document owner)
### Attendees
* Curtis Mirci, Dave Vieglais, Randy Wilson, Karen Hanson, Donny Winston, John Kunze

### Goals

* N2T stats, enriching legacy NAANs

### Discussion items

| Item | Owner |
|:--|:--|
| Announcements? Any news items we should blog about? Any calls for papers, submission deadlines, <br>upcoming meetings we should note? See Calendar of Events ([ARKA-Calendar](https://github.com/arks-org/arks.github.io/wiki/ARKA-Calendar)). | all |

* rw: will look into genealogists who should permalinks
* jk: dcmi and ipres tutorials coming in Oct and Nov
* dw: 3rd FAIR dig objects in Vienna 2026, want to submit on ARKs; https://fairdo.org/fdo-conference-2026/ submissions due Oct 26. I’m working on an abstract on using ARKs for “FAIR Digital Objects”. Vienna March 2026
* rw: will look into genealogists who should be using permalinks
* jk: dcmi and ipres tutorials coming in Oct and Nov
* dw: 3rd FAIR dig objects in Vienna 2026, want to submit on ARKs
* rw: could we get calendar help from AI? i've been getting co-pilot to set up stuff for me, eg, gemini for image recognition. You still have to know your stuff.
* kh: agreed, AI is great for experienced professionals; but harder for the less experienced

| Item | Owner |
|:--|:--|
| followup on classic to modern ARKs | |

* this is the month we said we'd be updating arks.org docs
* volunteers to help editing the web site (github pages)? 🙋‍♂️-dw
* jk: shall we update site pages with modern ARKs but leave past post using classic?
* cm, rw: yes
* dv: btw, pretty soon people won't be able to commit directly to the main branch of arks.org repo due to huge spate of supply chain attacks; going forward, the process for making changes will be via PR
* dv: we don't want to create an impediment, and some ARKA members would likely have sufficient privilege to approve PRs; best to use branch that's not main
* jk: speaking of changes to branches other than main, I've experienced an endless loop where upstream is constantly one commit ahead of downstream or vice vers
a; I'll try to reproduce and share it
* dw: i'm willing to get more involved in website editing

| Item | Owner |
|:--|:--|
| N2T resolution stats? | |

* continuing discussion from last time
  * [NAAN stats page](https://arks.org/naan/stats/) features, performance, relation to [NAAN search UI](https://cdluc3.github.io/naan_reg_priv/)
  * coming up with a wishlist that CDL can rank according to difficulty
  * larger changes and feature requests https://github.com/CDLUC3/arks-n2t-roadmap
* dv: n2t logs are internal, in theory we could bubble some of those up; the focus right now is cleaning up loose ends
* dv: helpful when roadmaps items are very specific and detailed, eg, ask for, say, number of hits per NAAN per day
* jk: possible for us to propose PRs for the search UI?
* dv; yes, the UI source under scripts dir
* jk: would like to see the old map.tsv functionality restored; will add to roadmap repo
* dv: private repos won't be able to have public pages, so there will be changes soon and it may be better to wait a bit on PRs

| Item | Owner |
|:--|:--|
| Enriching legacy records to catch up to new records | |

* strategy -- CSV file?
* jk: how to add orgtype to old records?
* dv: just submit a two column google sheet using terms from same controlled vocab of new form

| Item | Owner |
|:--|:--|
| Followup on recent URI/ARK hyphen encoding issue | |

* dv: will be making hyphens configurable per-NAAN; classic vs modern is configurable already via redirect template

### Zoom chat
```
11:05:59 From Donny to Everyone:
    https://fairdo.org/fdo-conference-2026/ submissions due Oct 26. I’m working on an abstract on using ARKs for “FAIR Digital Objects”. Vienna March 2026

11:10:52 From Donny to Everyone:
    I’ve been liking Kagi Assistant
11:13:36 From Donny to Everyone:
    Kagi Assistant’s “Study” mode is interesting, as it is prompted to withhold answers. It keeps asking follow-up questions. Can get annoying of course. 🙂
11:26:07 From Donny to Everyone:
    https://github.com/arks-org/arks.github.io/tree/dev is 289 commits behind  main , so looks like we aren’t using a branch-from-and-merge-to-dev + periodically-merge-to-main strategy.
11:41:31 From Donny to Everyone:
    @Dave Vieglais is CDL planning to use/extend the U.S. Web Design System (USWDS)? https://designsystem.digital.gov/ Or another “package” for accessibility? Just curious.
```

### New action items
- [ ] add UI change proposal to roadmap repo
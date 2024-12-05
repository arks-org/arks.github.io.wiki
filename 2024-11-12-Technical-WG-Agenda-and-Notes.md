### Attendees
* Curtis Mirci, Dave Vieglais, Karen Hanson, Donny Winston, Greg Janee, John Kunze

### Goals

* review /.well-known/ark draft

### Discussion items

| Item | Owner |
|:--|:--|
| Announcements | all |

* BnF ARK resolver update
* new blog posts:
  * https://arks.org/news/2024-11-04-ark-community-highlight-wacren/
  * https://arks.org/news/2024-11-07-community-update-1400-ark-organizations/
  * https://arks.org/news/2024-11-11-arklet-frick-ark-minter-resolver-tool/

* dv: are there mechanisms for orgs to raise awareness about other ark resolvers within the org?
* jk: maybe arka should publish some guidelines
* dv: wonder if we could do a report on an ARK orgs -- diagnostic health orgs
* jk: please boost the new blog posts

* dw: would n2t stats be possible?
* dv: it might be easy, I'll look into it; maybe send log summary to NAAN contact person
* dw: is there documentation on how to set up n2t?
* dv: it's a work in progress

| Item | Owner |
|:--|:--|
| Any news items we should blog about? Any calls for papers, submission deadlines, <br>upcoming meetings we should note? See Calendar of Events ([ARKA-Calendar](https://github.com/arks-org/arks.github.io/wiki/ARKA-Calendar)). | all |

kh: I plugged ARKs at the Open Book Future project

| Item | Owner |
|:--|:--|
| New spec with .well-known (discussed 2023.05.09) | |

* https://datatracker.ietf.org/doc/draft-kunze-ark/
* [diffs here](https://github.com/arks-org/arkspec/commit/905e56672488d41c33091143c19caaca241396c8)

* gj: what is the role of n2t
* jk: n2t is a global ark resolver
* dv: i'd like to change mention to talk about a top-level (N2T is an instance of a top-level resolver); any resolver that's authoritative should know about the NAAN registry
* dw: maybe list requirements of a top-level resolver eg, n2t could be "where to go if you don't"
* jk: should .well-known list more than one resolver service?
* dw: could show a list of prioritized service, ending in n2t.net
* dv: what is the role of .well-known? given growth, maybe there's a geo-split in the future for global resolution?
* jk: so ok with one line?
* cm, dv, dw: yes

| Item | Owner |
|:--|:--|
| NAAN processing update from CDL | Dave |

* dv: chipping away at converting to a json format for easier editing there was a duality of registries doing backend maintenance

| Item | Owner |
|:--|:--|
| stakeholder sign off approving new form ARKs (ark: vs ark:/) | all |

* ARKs will "appear" to break when out in the wild your published ARKs flip to the other form
* not a good look -- when/how can we move forward with big stakeholder buy-in?

* dv: n2t can handle both

| Item | Owner |
|:--|:--|
| number of ARK tool code repos growing | all |

* didn't get to these

* do we have a role in recommending?
* can we help with bug fixes, committers, etc?
  * repos not updated, repos lacking dev support

| Item | Owner |
|:--|:--|
| Action items from last time | all |

* didn't get to these

- [ ] Randy will look into blog post about FS use of Accept headers

| Item | Owner |
|:--|:--|
| Revisiting procedures to update arks.org static pages | John |

* didn't get to these last time
* Summary: edit main branch of arks-org/arks.github.io, look at rendering (hourly syncs with arks.org)
* More cautious: fork own copy, edit its main branch, look at rendering; ok? merge with upstream
* More efficient: install jekyll, render instantly without git-commit, git-push to render
* See https://docs.google.com/document/d/13KIygiQ6zWpRfTiLeEru-x5oFsJZb4YW6qbSmVHhkkE/edit

### Zoom chat
```
08:04:26 From John Kunze to Everyone:
    https://github.com/arks-org/arks.github.io/wiki/2024-11-12-Technical-WG-Agenda-and-Notes
08:14:53 From Donny to Everyone:
    Is the idea here to e.g. develop “usage/stats” functions in <https://github.com/CDLUC3/N2T> so that n2t.net as deployed can provide such a service to its forwardees?
08:25:21 From Donny to Everyone:
    Anyone heard of this one? https://site.uit.no/muninconf/
08:26:03 From Donny to Everyone:
    Tromsø, Norway
08:26:05 From Karen Hanson (she/her) to Everyone:
    Open Book Futures is it's new name, was COPIM
08:34:26 From Donny to Everyone:
    Idea: add backup service in .well-known/ark response. Default is “https://n2t.net/“
08:38:34 From Donny to Everyone:
    Also, this diff is a symptom of the mis-fit of having N2T discussed in the spec
08:51:53 From Donny to Everyone:
    https://www.rfc-editor.org/rfc/rfc8615
08:52:41 From Donny to Everyone:
    https://www.iana.org/assignments/well-known-uris/
08:53:58 From Donny to Everyone:
    https://github.com/arks-org/arks.github.io/issues
```

### New action items

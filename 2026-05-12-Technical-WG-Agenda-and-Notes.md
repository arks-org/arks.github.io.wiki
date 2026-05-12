### Attendees

* 

### Goals

* shoulder creation and maintenance; replication

### Discussion items

| Item | Owner |
|:--|:--|
| Announcements? Any news items we should blog about? Any calls for papers, submission deadlines, <br>upcoming meetings we should note? See Calendar of Events ([ARKA-Calendar](https://github.com/arks-org/arks.github.io/wiki/ARKA-Calendar)). | all |

* May 7 [Community Call slides (under construction)](https://github.com/arks-org/arks.github.io/wiki/2026-05-07-Open-ARK-Community-Call-Agenda-and-Notes)
* New [ARK spec diffs](https://author-tools.ietf.org/iddiff?url2=draft-kunze-ark-43)
* Version for CDL review of [ARK documentation site](https://arks-org.github.io/arks26.github.io/)

| Item | Owner |
|:--|:--|
| clarifying N2A (n2t.net+arks.org) shoulder request | |

* At last meeting, approved spending time to advise the NAAN WG on shoulder issues
* Old shoulder form defunct; how do users request shoulders
  - under shared NAAN
  - under their own NAAN?
  - backing out to first principles, are shared NAANs the way forward today given new flexibility of NAAN? 

* Draft shoulder creation procedure:

Create a new testing shoulder, in this case ark:99999/mk0, by copying an existing shoulder file. This can be done purely through the Github UI, but in a Unix shell with a recently updated fork of the repo, the steps look like

     cp naan_records/9/99999_fk4.json naan_records/9/99999_mk0.json

editing the copy to match the requester's information, and then committing the change. Finally, use git pull to update the local repo, then push the new record back to the main repo. Finally, on Github, run the workflow `build_public_gh_pages`, wait for an hour, and test that it works. For example, the shell command

    curl -IL https://n2t.net/ark:99999/mk0foobar

should redirect to the configured target with the "foobar" suffix. Alternately, you can test that URL in a browser.

| Item | Owner |
|:--|:--|
| Idea: NAAN extensions | |

* With modern ARKs, we have lots of latitude. What new affordances, carefully planned and scoped, could modern NAANs provide?
* Proposal to extend NAANs and simplify common shoulder creation.

     https://docs.google.com/document/d/1JEiGDEuLUx2iJ8dXDCWKlYX6SqieN79i2Y9EgOGW6Ww/edit?tab=t.0

| Item | Owner |
|:--|:--|
| Zulip public rollout | |

* what does that look like?
* code of conduct violations?
* risk of requests for support going unanswered

| Item | Owner |
|:--|:--|
| exploration of NAAN expansion | |

* 

| Item | Owner |
|:--|:--|
| replica requirements; create recipe/scripts to make setting up a replica simple | |

* 

### Zoom chat
```
```

### Old action items

- [ ] convert ARK URI registration to modern ARKs 
### Attendees

* 

### Goals

* shoulder forwarding; resolver replica

### Discussion items

| Item | Owner |
|:--|:--|
| Announcements? Any news items we should blog about? Any calls for papers, submission deadlines, <br>upcoming meetings we should note? See Calendar of Events ([ARKA-Calendar](https://github.com/arks-org/arks.github.io/wiki/ARKA-Calendar)). | all |

* May 7 ARK Community Call, 0800 PT / 1100 ET / 1500 UTC

| Item | Owner |
|:--|:--|
| expanding N2A (n2t.net+arks.org) resolver service offering: shoulder forwarding | |

* Reminder: a shoulder is a NAAN + a few more chars
  * eg, 12345/r3 is a shoulder that subdivides the namespace of the 12345 NAAN
* Shoulders are good for subdividing a namespace for different ARK assignment streams, eg, should devoted to ArchivesSpace objects
  * separate forwarding rules helps in case a different org takes over maintenance
  * shoulders can help some website have trouble with local forwarding
* Right now N2A forwards NAANs and a few shoulders
  * NAAN curators don't have the training or knowledge of anything other than NAAN forwarding

* Supporting safe semantics: that's what _shared NAAN_ shoulders are for
* Four _shared NAANs_:
  * 99152 concepts
  * 99166 agents (people, groups, agents)
  * 99999 test ARKs
  * 12345 example ARKs  
  * there's a Shoulder request form just for shared NAAN shoulders (curators untrained in it)

| Item | Owner |
|:--|:--|
| Zulip public rollout | |

* volunteer to monitor public participation?

| Item | Owner |
|:--|:--|
| replica requirements; create recipe/scripts to make setting up a replica simple | |

* need technical proof of concept first
* need strong assurance that (a) replica is accurate and (b) up-to-date with latest NAAN registry info
* need organization willing to host, monitor, and maintain replica
* later, approach CDL for DNS changes to add replica to pool of

### Zoom chat
```
```

### Old action items

- [ ] convert ARK URI registration to modern ARKs 
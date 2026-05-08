### Attendees

* Karen Hanson, Julien Raemy, Paul Walk, Roxana Maurer, Randy Wilson, Curtis Mirci, John Kunze

### Goals

* shoulder forwarding; resolver replica

### Discussion items

| Item | Owner |
|:--|:--|
| Announcements? Any news items we should blog about? Any calls for papers, submission deadlines, <br>upcoming meetings we should note? See Calendar of Events ([ARKA-Calendar](https://github.com/arks-org/arks.github.io/wiki/ARKA-Calendar)). | all |

* May 7 ARK Community Call, 0800 PT / 1100 ET / 1500 UTC [registration](https://unt.zoom.us/meeting/register/q8J0SUHnS5SkVnaLAqXTzQ)
* rm: managing ARKs as regional provider
* pw: COAR pushing ARKs from lower resourced orgs
* jk: BTW, if folks are interested in website progress (not reviewed), see https://jkunze.net/arks.github.io/
* rm: WTO interested in ARKs; I'll contact them about obtaining a NAAN
* rw: will forward contact for RootsTech conference and send slides from 2016 preso

| Item | Owner |
|:--|:--|
| clarifying N2A (n2t.net+arks.org) resolver service offering for shoulder forwarding | |

* Reminder: a shoulder is a NAAN + a few more chars
  * eg, 12345/r3 is a shoulder that subdivides the namespace of the 12345 NAAN
  * any number of shoulders are possible
  * forwarding rules for shoulders take precedence over forwarding rule for the NAAN

* Shoulders are good for subdividing a namespace for different ARK assignment streams, eg, should devoted to ArchivesSpace objects
  * namespaces can split: separate forwarding rules helps in case a different org takes over maintenance
  * shoulders can help websites that have trouble with local forwarding
* Right now N2A forwards NAANs and a few shoulders
  * NAAN curators don't have the training or knowledge of anything other than NAAN forwarding
  * should we work with NAAN WG to clarify how to register and forward shoulders via N2A?

* Supporting durable (safe) semantics: that's what _shared NAAN_ shoulders are for
* Four _shared NAANs_:
  * 99152 concepts
  * 99166 agents (people, groups, agents)
  * 99999 test ARKs
  * 12345 example ARKs  
* there's a Shoulder request form just for shared NAAN shoulders (curators untrained in it)
  * eg, 99152/h5 is for the yamz.net service
  * 99166/w6 is for SNAC ARKs
  * 99999/fk4 is for EZID test ARKs
* Clunky; possible way to let any NAAN holder autonomously choose durable (safe) semantics
  * no shoulder, no shoulder registration step for implementers or curators
  * how: reserve a NAAN qualifier char (terminal), eg, for NAAN 88888
    * ark:88888c/foo --> this is a concept
    * ark:88888g/foo --> this is an agent
    * ark:88888x/foo --> this is an example

Discussion
* jk: can we work with the NAAN wg?
* cm: any limit on numbers of shoulders?
* pw: shoulders are for downstream namespace management; would we prefer them to do it downstream if they could do it? how would this scale if unconstrained?
* pw: do we care one way or the other about distributing shoulder maintenance? promote decentralization as a philosophical principle?
* jk: promoting decentralization and indedendence is important; IMO encourage and educate about not being dependent
* all: ok with spending time on this next few meetings

| Item | Owner |
|:--|:--|
| Zulip public rollout | |

* volunteer to monitor public participation?
* zulip invites have been sent to this working group

| Item | Owner |
|:--|:--|
| replica requirements; create recipe/scripts to make setting up a replica simple | |

* did not have time to discuss this topic
* need technical proof of concept first
* need strong assurance that (a) replica is accurate and (b) up-to-date with latest NAAN registry info
* need organization willing to host, monitor, and maintain replica
* later, approach CDL for DNS changes to add replica to pool of available resolvers

### Zoom chat
```
```

### Action items

- [ ] rw: will forward contact for RootsTech conference and send slides from 2016 preso
- [ ] convert ARK URI registration to modern ARKs 
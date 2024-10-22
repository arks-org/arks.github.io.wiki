### Attendees
* Roxana Maurer, Dave Vieglais, Randy Wilson, John Kunze, Donny Winston

### Goals
* broken image link puzzle, resolver inflections

### Discussion items

| Item | Owner |
|:--|:--|
| Announcements | all |

* should we replace this image? BnF image ARK at bottom of arks.org reported not working for Chrome users:
  https://n2t.net/ark:/12148/btv1b8449691v/f29
* dv: may be related to security updates not available in other browsers
* rw: not working for curl either; first 304, then reporting 402? (payment required)

* rm: event coming up where I'll do a preso; https://cna.public.lu/en/events/2024/digitaldays.html
"Persistent identifiers (ARKs) for long-term access to Luxembourg's digital heritage"
* jk: preso at LD conf

| Item | Owner |
|:--|:--|
| Any news items we should blog about? Any calls for papers, submission deadlines, <br>upcoming meetings we should note? See Calendar of Events ([ARKA-Calendar](https://github.com/arks-org/arks.github.io/wiki/ARKA-Calendar)). | all |


| Item | Owner |
|:--|:--|
| New github wiki considered version of record, some confluence<br>conversion work still ahead; volunteers welcome | |


| Item | Owner |
|:--|:--|
| Any final reflections on the June 24 [N2T.net](https://n2t.net) + [arks.org](https://arks.org/) resolver upgrade? | Dave |

* dv: lots of little things to clean up, behavior optimized for ARKs, not sure how to proceed wrt the hundreds of schemes     because n2t no longer holds info for individual ids
* dv: for idinfo, each resolver in the chain should have consistent responses to build up a document
* jk: could be addressed by best practices
* dv: best done in the ARK spec
* [n2t.net/pdb:](https://n2t.net/pdb:) not working -- compare to [legacy-n2t.n2t.net/pdb:](https://legacy-n2t.n2t.net/pdb:)
* dv: on legacy n2t some resources still being accessed

| Item | Owner |
|:--|:--|
| ARKs with or with first slash (ark:/ vs ark:) | all |

rw: current plan is to normalize shorter ark to longer ark
    can't do it easily for the payload
rw: FS will deal with the problem if it shows up
jk: older implementors may wish to normalize to long form indefinitely

| Item | Owner |
|:--|:--|
| Action items from last time | all |

* didnt get to these

- [ ] Dave will see about MIT license for arks.org repo
- [ ] John to add .well-known to ARK spec
- [ ] Randy will look into blog post about FS use of Accept headers

| Item | Owner |
|:--|:--|
| Revisiting procedures to update arks.org static pages | John |

* didnt get to these
* Summary: edit main branch of arks-org/arks.github.io, look at rendering (hourly syncs with arks.org)
* More cautious: fork own copy, edit its main branch, look at rendering; ok? merge with upstream
* More efficient: install jekyll, render instantly without git-commit, git-push to render
* See https://docs.google.com/document/d/13KIygiQ6zWpRfTiLeEru-x5oFsJZb4YW6qbSmVHhkkE/edit

### Zoom chat
```
08:06:51 From John Kunze to Everyone:
    https://github.com/arks-org/arks.github.io/wiki/2024-10-08-Technical-WG-Agenda-and-Notes
08:13:25 From Donny to Everyone:
    What I get via `curl -IL`:

    $ curl -IL 'https://n2t.net/ark:12148/btv1b8449691v/f29'
    HTTP/2 302
    date: Tue, 08 Oct 2024 15:12:29 GMT
    content-type: application/json
    content-length: 254
    location: https://arks.org/ark:12148/btv1b8449691v/f29
    server: Unit/1.32.1

    HTTP/2 302
    date: Tue, 08 Oct 2024 15:12:29 GMT
    content-type: application/json
    content-length: 281
    location: http://ark.bnf.fr/ark:/12148/btv1b8449691v/f29
    server: Unit/1.32.1

    HTTP/1.1 302 D�plac� Temporairement
    Date: Tue, 08 Oct 2024 15:12:30 GMT
    Server: Apache
    Location: https://gallica.bnf.fr/ark:/12148/btv1b8449691v/f29
    Vary: User-Agent

    HTTP/2 200
    set-cookie: JSESSIONID=B37419B9E37F1062483CF491CADDB1CC; Path=/; Secure; HttpOnly
    content-type: text/html;charset=UTF-8
    content-language: fr-FR
    content-length: 626271
    strict-transport-security: max-age=31536000; includeSubDomains; always
    vary: User-Agent
    date: Tue, 08 Oct 2024 15:12:30 GMT
    server: Apache
08:15:19 From Donny to Everyone:
    “strict-origin-when-cross-origin” ?
08:16:25 From Roxana Maurer (NLibLux) to Everyone:
    https://cna.public.lu/en/events/2024/digitaldays.html
    "Persistent identifiers (ARKs) for long-term access to Luxembourg's digital heritage"
08:17:28 From Dave Vieglais to Everyone:
    Replying to "“strict-origin-when-..."

    That may be the issue for rendering the page in the arks.org site.
08:17:42 From Donny to Everyone:
    I get get https://gallica.bnf.fr/ark:/12148/btv1b8449691v/f29 in chrome
08:20:42 From Donny to Everyone:
    Ooh, https://ark.bnf.fr/ark:/12148/btv1b8449691v/f29 fails in chrome but the insecure version http://ark.bnf.fr/ark:/12148/btv1b8449691v/f29  works
08:20:42 From Donny to Everyone:
    (The latter is in the curl redirect chain)
08:21:10 From Roxana Maurer (NLibLux) to Everyone:
    Maybe this article Implementing Free Persistent Identifiers in a Scientific Journal Management System Alternatively to DOI https://doi.org/10.14429/djlit.44.5.19891 as a blog post?
08:22:22 From Randy Wilson to Everyone:
    Reacted to "I get get https://ga..." with 👍
08:22:32 From Donny to Everyone:
    https://doi.org/10.14429/djlit.44.5.19891 doesn’t resolve for me…?
08:23:45 From Roxana Maurer (NLibLux) to Everyone:
    https://publications.drdo.gov.in/ojs/index.php/djlit/article/view/19891
08:24:55 From Donny to Everyone:
    Is it intentional that the DOI doesn’t resolve for that lol? 😂
08:25:27 From Roxana Maurer (NLibLux) to Everyone:
    Reacted to "Is it intentional th..." with 😂
08:27:35 From Donny to Everyone:
    https://hopper.rslv.xyz cool
08:29:16 From Greg Janée to Everyone:
    Sorry for being late
08:46:16 From Donny to Everyone:
    Perhaps origins can allow (meta-)resolvers to cache object metadata via a mechanism analogous to the HTTP Cache-Control header?
08:55:11 From Donny to Everyone:
    So the decision there would be to (1) embed schema.org json-ld in html responses versus (2) implement ?info responses?
```

### New action items

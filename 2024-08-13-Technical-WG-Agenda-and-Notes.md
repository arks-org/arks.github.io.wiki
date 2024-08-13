# 2024-08-13 Technical WG Agenda and Notes

### Attendees
* 

### Goals
* 

### Discussion items

| Item | Owner |
|:--|:--|
| Announcements | all |
* Tom Creighton retiring from ARKA and turning it over to Randy Wilson (also of FamilySearch).
* 2nd note

| Item | Owner |
|:--|:--|
| Any news items we should blog about? Any calls for papers, <br>submission deadlines, upcoming meetings we should note? <br>See Calendar of Events ([[ARKA-Calendar]]). | all |
* notes...

| Item | Owner |
|:--|:--|
| Status of confluence to github wiki conversion <br>Markdown workarounds: no lists in tables, no real hierarchy,<br>no hyphens in filenames  | John (and thanks to Karen) |

* Markdown plus minor HTML (&lt;br&gt;) can fix many things
* Tables a little awkward (eg, must have header, blank or otherwise)
* Can have directories, but dirs don't appear in links (so all filenames have to be unique, like this agenda doc's)
* Filename repeats title (violating DRY), and don't put hyphens in the agenda filename, else the fix:
`git pull; git mv '2024'$'\342\200\220''08'$'\342\200\220''13-Technical-WG-Agenda-and-Notes.md' 2024-08-13-Technical-WG-Agenda-and-Notes.md`
* notes...

| Item | Owner |
|:--|:--|
| Any final reflections on the June 24 [N2T.net](https://n2t.net) + [arks.org](https://arks.org/) resolver upgrade? | Dave |

* [n2t.net/pdb:](https://n2t.net/pdb:) not working -- compare to [legacy-n2t.n2t.net/pdb:](https://legacy-n2t.n2t.net/pdb:)
* notes...

| Item | Owner |
|:--|:--|
| Action items from last time | all |

- [ ] Dave will see about MIT license for arks.org repo
- [x] John will add issue about missing redirects for blog->news
* notes...

| Item | Owner |
|:--|:--|
| Trying out procedures to update arks.org static pages | John |

* Summary: edit main branch of arks-org/arks.github.io, look at rendering (hourly syncs with arks.org)
* More cautious: fork own copy, edit its main branch, look at rendering; ok? merge with upstream
* More efficient: install jekyll, render instantly without git-commit, git-push to render
* notes...

### New action items
- [ ] ...

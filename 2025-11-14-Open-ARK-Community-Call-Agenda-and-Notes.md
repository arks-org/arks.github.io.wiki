Attending: 48 participants. 
Duration: 60 minutes.

### Agenda

Welcome (purpose and structure of meeting) (Mark Phillips, 2 mins)
- ARK landscape (John Kunze, 7 mins)
- ARK infrastructure (Adam Buttrick, 7 mins)
- Questions and discussion (14 mins)
- ARKs at FamilySearch (Randy Wilson, 7 mins)
- ARKs and WACREN (Omo Oaiya, but may have to cancel, 7 mins)
- Questions and discussion (6 mins)
- Discussion of audience wishes for future ARK community meetings (10 mins)

[Presentation slides](https://docs.google.com/presentation/d/11BLct_FhQIl9jgaFPfpisclrYcjtbYOmhIia9XHDIeo/edit?usp=sharing)

### Notes from presentations and participant questions

* What is the ARK discussion forum for? Is that for ARK Alliance only or open to general ARK implementations?
* What should be the function of the ARK Alliance Lists, given other sources (eg, the PIDForum)
* Deirdre Joyce: is there coaching to help as sounding board to think through?
* John Kunze: maybe we could have informal monthly office hours
* Adeyemi: we work close to WACREN, which is using Invenio; how to acquire technical skills to do our DSpace implementation?
* Lautaro Matas: we're working on dspace in Brazil
* Charles Blair: will a copy of the slide be available? we at U. of Chicago have tools that could be generalized and shared; what is the expected downtime for the n2t resolver? downtime of 1 hour a year not acceptable
   * N2T seldom uses its advertised maintenance window Sunday mornings; real downtime is measured in minutes per year, compared to days per year for mainstream PID resolvers
* Elizabeth McAulay: we mint ARKs with EZIDs; for other systems need best practices, or good practices
*  Awesome list of ARK tools/services
   * thank you!
* From an ARK documentation point of view, are there any institutional ARK policy or ARK namespace documents that could be shared?
  * yes, several ARK orgs publish their policy docs (eg, CDL, BnF)
* When to use n2t vs your own resolver?
* Ed Summer: Perhaps there’s a good lesson there about using database primary keys in your URLs/ARKs
* Can you follow up with and email about how ARKA will respond to questions ideas from the call?
* What gets an ARK/why What doesn't get an ARK? Why?

### Action items
- [ ] send follow up email about how we will respond to questions and ideas from the call (eg, "office hours")
- [x] make slides available

### Zoom chat
```
2025-11-14
10:16:08 From Adam Buttrick to Everyone:
	https://github.com/CDLUC3/arks-n2t-roadmap
10:17:08 From Adam Buttrick to Everyone:
	https://ror.org/
10:17:25 From Rachel Myers to Everyone:
	We're at the beginning of investigation on how to implement ARKS at our university.  What is everyone using to manage and mint their ARKS that may not be on the ARK website?
10:18:24 From Rachel Myers to Everyone:
	We're in the same bucket as Deirdre.
10:18:38 From Amanda Fowler to Everyone:
	Yes, please - same for us at Boston Univ. too!
10:18:59 From Torsten Fratzke to Everyone:
	same for us here in Switzerland
10:19:22 From Deirdre Joyce to Everyone:
	Yes, we’d like to get from theory to PRACTICE!!
10:19:31 From Tommy Keswick to Everyone:
	Replying to "We're at the beginning of investigation on how to ...":
	We have an existing S3-based resolver that utilizes the metadata redirect property of S3 objects, and I’m writing a custom minter that will add ARK objects to that bucket pairing it with a CloudFront function that handles the parsing of paths if something is potentially an ARK. (Caltech Library)
10:19:41 From John Chodacki to Everyone:
	Maybe a ARK space at https://pidforum.org/ ?
10:20:33 From Mark Phillips to Everyone:
	https://arks.org/community/
10:24:53 From Lautaro Matas to Everyone:
	We, LA Referencia, are going to develop integrations for dspace, dataverse and ojs for our dARK implementation, we want to have a general implementation for dspace, pid agnostic
10:27:00 From Ed Summers to Everyone:
	@Charles Blair is there an advantage to using n2t.net when you have your own resolver?
10:35:26 From Torsten Fratzke to Everyone:
	From an ARK documentation point of view, are there any institutional ARK policy or ARK namespace documents that could be shared? They would be very helpful for us getting started and ensuring everything is documented correctly.
10:36:56 From Ed Summers to Everyone:
	Perhaps there’s a good lesson there about using database primary keys in your URLs/ARKs?
10:38:30 From Tommy Keswick to Everyone:
	Replying to "Perhaps there’s a good lesson there about using da...":
	I’m looking at you, nearly every repository and CMS… 👀😆
10:38:49 From Gabriel Müller to Everyone:
	@Torsten Fratzke not sure if that's the level you're looking for, but we wrote a PID policy last here here in Basel, which includes some thoughts on arks
10:40:44 From Torsten Fratzke to Everyone:
	Replying to "@Torsten Fratzke not sure if that's the level you'...":
	@Gabriel Müller yes, this is exactly the kind of information. Would you be able to share this PID policy?
10:41:17 From John Kunze to Everyone:
	More on WACREN: https://arks.org/news/2024-11-04-ark-community-highlight-wacren/
10:41:43 From Gabriel Müller to Everyone:
	Replying to "@Torsten Fratzke not sure if that's the level you'...":
	certainly, if you give me your email I can send it to you. We can also talk if you'd like
10:42:42 From Torsten Fratzke to Everyone:
	Replying to "@Torsten Fratzke not sure if that's the level you'...":
	perfect. I would be happy to connect. My e-mail is: torsten.fratzke@wto.org
10:45:09 From Lindsey Memory to Everyone:
	We adapted a few open source things at BYU to create an in-house minter and resolver recently. Here is our Project Charter for our IT group and our eventual data template. https://byu.box.com/s/g7vy6lf6gd4rpgiova3ebxge2ongbcod We had to have quite a bit more exploration after turning in the charter, but we have gotten there in the end. Functionalities include minting and resolving single or multiple ARKs, editing single or multiple via an excel export/import, adding users, deleting ARKs, adding shoulders, and redirecting retired hdl.lib.byu.edu hits. We primarily use ARKs for identifiers for manuscript items and ETDs and supplying link permanence (knock on wood). One day I'd like to add an API to help trigger ARK creation and forward metadata changes back and forth between repositories.
10:45:29 From Lautaro Matas to Everyone:
	https://www.dark-pid.net
10:46:22 From Lindsey Memory to Everyone:
	Replying to "@Torsten Fratzke not sure if that's the level you'...":
	me too: lindsey_memory@byu.edu
10:46:49 From Rachel Myers to Everyone:
	Replying to "@Torsten Fratzke not sure if that's the level you'...":
	We would like a copy as well if possible: Rsenese@gsu.edu
10:47:35 From Elizabeth McAulay to Everyone:
	I think we kind of do that through our Modern Endangered Archives Program.
10:48:00 From Elizabeth McAulay to Everyone:
	About MEAP: https://meap.library.ucla.edu/
10:48:13 From Lautaro Matas to Everyone:
	We are implementin arks as a public good without any cost for the instiutions
10:48:27 From Elizabeth McAulay to Everyone:
	And then the resulting collections and items are available: https://digital.library.ucla.edu/catalog?f%5Bprogram_sim%5D%5B%5D=Modern+Endangered+Archives+Program
10:48:42 From Lautaro Matas to Everyone:
	Each instutions has his own naan
10:51:03 From Elizabeth McAulay to Everyone:
	https://digital.library.ucla.edu/catalog/ark:/21198/z1dn88n1
10:52:17 From Ed Summers to Everyone:
	“Would do again” 💯
10:53:49 From Adam Buttrick to Everyone:
	Replying to "https://digital.library.ucla.edu/catalog/ark:/2119...":
	Since you’re an EZID user, feel free to reach out to me if you’d like to work on a project to update your ARKs in our service, such that they’re globally resolvable in N2T - adam.buttrick@ucop.edu!
10:56:15 From Tommy Keswick to Everyone:
	In our not-just-ARKs S3/CloudFront resolver we check for “ark:” and if it doesn’t have our NAAN we do the courteous thing of forwarding it to n2t.net that will hopefully resolve for users.
10:56:45 From Mary Zheng to Everyone:
	Replying to "https://digital.library.ucla.edu/catalog/ark:/2119...":
	May I know if each page in one item ,need an ark assigned to a page?
10:57:00 From Lautaro Matas to Everyone:
	Replying to "In our not-just-ARKs S3/CloudFront resolver we che...":
	we are doing the same in our resolver
10:57:49 From Mark Phillips to Everyone:
	Frequency, Time of Day, Length
10:58:09 From John Chodacki to Everyone:
	This has been really great. Thank you for hosting the discussion!
10:58:17 From Lindsey Memory to Everyone:
	Hearing people's data structure, how ARKs are integrated into workflows, how their infrastructure needs to change over time.
10:58:20 From Rachel Myers to Everyone:
	DLF Project Managers have a Mentor/Mentee Program.  Would that be something to consider here?
10:58:37 From Adam Buttrick to Everyone:
	Replying to "https://digital.library.ucla.edu/catalog/ark:/2119...":
	@Mary Zheng This depends on how the URLs for your local resources are structured, but you can potentially make use of the suffix passthrough functionality to point at the pages: https://arks.org/about/ark-naans-and-systems/#feature-suffix-passthrough
10:58:40 From Elizabeth McAulay to Everyone:
	Off to next hour’s activity. Thank you aoo
10:58:41 From Tommy Keswick to Everyone:
	I’d love to see quick case studies / implementations. It gets my mind going. I really liked Randy’s presentation because it is outside of what I do and I could think from another angle.
10:58:42 From Elizabeth McAulay to Everyone:
	!*all
10:59:09 From Mary Zheng to Everyone:
	Replying to "https://digital.library.ucla.edu/catalog/ark:/2119...":
	Thank you:)
10:59:41 From Gabriel Müller to Everyone:
	Time and Length is great IMO. Maybe quarterly would be a good frequency?
11:00:16 From Torsten Fratzke to Everyone:
	How to get started and implementation guides would be very interesting
11:00:17 From Tobias Hendrickx to Everyone:
	thanks!
11:00:22 From Rachel Myers to Everyone:
	Thank you everyone!
11:00:23 From Loïc Jaouen to Everyone:
	thanks
11:00:28 From Ludvík Steiner to Everyone:
	Thank you all
11:00:30 From Athanasios Velios to Everyone:
	Many thanks.
11:00:31 From Kate Flynn to Everyone:
	Thank you!
11:00:33 From Torsten Fratzke to Everyone:
	thank you everyone!
11:00:36 From Ed Summers to Everyone:
	Thank you for being persistent in your support for persistent ids!
11:01:06 From Leslie Chan to Everyone:
	Thank you all!
```
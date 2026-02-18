<?xml version="1.0" encoding="UTF-8"?>
<rfc
      xmlns:xi="http://www.w3.org/2001/XInclude"
      category="info"
      docName="draft-ark-uri-scheme-00"
      ipr="trust200902"
      obsoletes=""
      updates=""
      submissionType="IETF"
      xml:lang="en"
      version="00">

  <front>
    <title>The ARK URI scheme</title>
    <seriesInfo name="Internet-Draft" value="draft-ark-uri-scheme-latest"/>
    <author fullname="Mario Xerxes Castel√°n Castro (Ksenia)" initials="M.X." surname="Castel√°n Castro">
       <organization>17beta</organization>
       <address>
         <email>ksenia@17beta.top</email>
       </address>
     </author>
     <date year="2020"/>
    <area>General</area>
    <workgroup>Internet Engineering Task Force</workgroup>
    <keyword>ark</keyword>
    <keyword>archival resource key</keyword>
    <keyword>URI scheme</keyword>
    <abstract>
       <t>This specification defines the <em>Archival Resource Key</em> (ARK) URI scheme that is especially suitable for persistent identifiers.</t>
       <t>Persistent identifiers for latest version of this document: <eref target="https://n2t.net/ark:21206/10015"/>.</t>
    </abstract>
  </front>
  <middle>
<section>
<name>Introduction</name>
<t>The ARK (Archival Resource Key) identifier scheme is flexible, dereferenceable and especially suitable for persistent identifiers. A founding principle of the design of the ARK scheme is that persistence is a matter of service not conferred by any particular identifier scheme; ARK is designed to ease the task of achieving persistence. This document specifies the technical details of the ARK system as an URI and IRI scheme and does not elaborate at length on the design rationale of the ARK system; for that see <xref target="Kunze_ARK" format="default"/>.</t>
</section>

<section>
<name>Conventions</name>
<t>The key words ‚ÄúMUST‚Äù, ‚ÄúMUST NOT‚Äù, ‚ÄúREQUIRED‚Äù, ‚ÄúSHALL‚Äù, ‚ÄúSHALL NOT‚Äù, ‚ÄúSHOULD‚Äù, ‚ÄúSHOULD NOT‚Äù, ‚ÄúRECOMMENDED‚Äù, ‚ÄúMAY‚Äù, and ‚ÄúOPTIONAL‚Äù in this document are to be interpreted as described in <xref target="req_words" format= "default"/>.</t>
<t>The terms ‚Äúidentifier‚Äù, ‚Äúresource‚Äù, ‚Äúrepresentation‚Äù, ‚Äúinformation resource‚Äù and ‚Äúnon-information resource‚Äù are used as described in <xref target="webarch" format="default"/>. For conciseness we use the term ‚Äúreferent‚Äù to mean the resource identified by an identifier. Note that identifiers are strings of characters, representations are strings of octets paired with an interpretation and resources are <em>abstract concepts</em> like the book ‚ÄúAlice‚Äôs Adventures in Wonderland‚Äù by Lewis Carroll or Zermelo-Fraenkel set theory.</t>
<t>The notation used to describe syntax is that described in <xref target="ABNF" format="default"/> extended as follows: A literal preceeded by ‚Äú<tt>~</tt>‚Äù matches any string that is equivalent when corresponding uppercase and lowercase codepoints in the range <tt>U+0000</tt> to <tt>U+007F</tt> are taken as equivalent. The syntax is augmented with set difference indicated by the operator ‚Äú<tt>-</tt>‚Äù whose precedence is between Alternative and Concatenation. All the syntactic terms defined in <xref target="ABNF" format="default"/> are referenced here.</t>
</section>
<section>
<name>Concepts</name>
<t>‚ÄúARK‚Äù stands for Archival Resource Key. The URI scheme defined in this document is named ‚ÄúARK scheme‚Äù. Every identifier that uses this scheme is called an ‚ÄúARK‚Äù. The ARK scheme is designed to ease the creation and maintenance of persistent and dereferenceable resource identifiers. An ARK may be used either to identify an information resource or a non-information resource. There are 3 forms of ARKs.</t>
<ul>
  <li><strong>Basic ARKs</strong> use the ‚Äúark‚Äù URI scheme and MUST NOT have an URI query nor URI fragment.</li>
  <li><strong>Extended ARKs</strong> differ from Basic ARKs only in that URI queries and fragments are allowed; every Basic ARK is an Extended ARK.</li>
  <li><strong>Embedded ARKs</strong> may use any URI scheme scheme and can be used to make ARKs easily dereferenceable by users.</li>
</ul>
<t>The following is an example of a Basic ARK: <tt>ark:12345/ax20315</tt>. ‚Äú<tt>ark</tt>‚Äù is the URI scheme ‚Äú<tt>12345</tt>‚Äù is the NAAN and ‚Äú<tt>ax20315</tt>‚Äù is the Name. The Embedded ARK <tt>https://n2t.net/ark:12345/ax20315</tt> corresponds to the above Basic ARK; being a web URI, it can potentially be accessed by any web browser without need for specific support for the ARK scheme.</t>
<t>A founding principle of the design of ARK is that persistence is a matter of the service provided by the resolver servicing a persistent identifier not conferred by the identifier scheme itself. Users MUST NOT automatically assume that any published ARK is a persistent identifier. Publishers of ARK that are commited to keep an ARK persistent SHOULD make this clear to the reader. For example, a publisher MAY state ‚ÄúPlease use the persistent identifer <tt>ark:12345/ax20315</tt> to reference this page‚Äù.</t>
<t>Every piece of information included in an identifier is subject to become invalid or obsolete with time. An <em>opaque</em> identifier is one that includes no manifest information about what resource it identifiers. When a NAA allocates ARKs that are intended as persistent identifiers, those ARKs are RECOMMENDED to be opaque. The URI that an ARK resolves to (if any) MAY be non-opaque.</t>

<section>
<name>Name Assigning Authority (NAA)</name>
<t>ARKs are assigned by NAAs (Name Assigning Authority). Each NAA has an unique NAAN (Name Assigning Authority Number), a string of characters that is included within all the ARKs it allocates. The NAAN is included in ARKs to partition the ARK namespace and avoid collisions between ARKs assigned by different NAAs. The NAA assigns the Name of an ARK that identifies an individual resource. An agent that wants to obtain a NAAN in order to assign ARK identifiers MUST register with the ARK Maintenance Agency <xref target="ARK_agency" format="default"/>. A NAA MAY transfer control over its NAAN space to a successor organization to take care of the ARKs it assigned.</t>
<t>The NAAN <tt>12345</tt> is reserved in perpetuity to be used in examples and NAAN <tt>99999</tt> is reserved in perpetuity for invalid ARKs. Applications that handle ARKs SHOULD NOT handle <tt>12345</tt> in any special way and SHOULD recognize NAAN <tt>99999</tt> as being invalid; the same rationale as in <xref target="resrv_domains" format="default"/> applies.</t>
<t>The ARK Maintenance Agency keeps the authoritative public registry of all NAA registered along with relevant associated data. See <xref target="registry" format="default"/>. As of the time of writing of the present document, the official registry is in a simple plain-text-based format described in a comment at the beginning of the registry itself.</t>
<t>Once a NAAN is assigned to a real organization that requested it (as opposed to an assignment that was done on a technical mistake or a misunderstanding) this assignment is permanent and MUST be kept in the registry for as long as the ARK system operates, which is to say, into the indefinite future.</t>
<t>Every NAA MUST contact the ARK Maintenance Agence when necessary to keep up to date the prefix of its authoritative resolver and in the same way SHOULD keep up to date the other information kept in the registry. A NAA MUST notify the ARK Maintenance Agency if it expects to stop existing or stop operating a resolver for its NAAN indefinitely (i.e.: notification is not required for temporary downtime of its resolver).</t>
</section>

<section>
<name>Qualifiers</name>
<t>An ARK MAY include a qualifier after the Name. The qualifier can have a ComponentPath and a VariantPath. The ComponentPath is delimited by slashes and indicates hierarchical structure. For example, the ARK <tt>ark:12345/ax20315/edition1/chapter5</tt> has VariantPath <tt>/edition1/chapter5</tt>. Publishing an ARK with a ComponentPath has the implication that the ARKs obtained by truncating the last segment of the ComponentPath and the previous slash is a container for the untruncated ARK. This semantic implication extends recursively until the ARK with no ComponentPath. Thus in the above example the hiearchical structure (from most general resource to least general) is</t>
<ol>
  <li><tt>ark:12345/ax20315</tt></li>
  <li><tt>ark:12345/ax20315/edition1</tt></li>
  <li><tt>ark:12345/ax20315/edition1/chapter5</tt></li>
</ol>
<t>These implied hierarchical semantics do not extend beyond the ARK with no ComponentPath. A string with no Name part like <tt>ark:12345</tt> is not an ARK. If a NAA wants to allocate a ARK to refer to itself, it MUST do so by allocating a Name under its NAAN like for any other resource.</t>
<t>The VariantPath is delimited by periods and indicates a language version, media type version, or similar variant of the Basic ARK obtained by stripping the VariantPath. The order of components within a VariantPath is meaningless. ARKs that differ only in order of VariantPath components identify the same resource. Example: The following ARKs are variants of <tt>ark:12345/ax20315</tt>:</t>
<ul>
  <li><tt>ark:12345/ax20315.en</tt> could indicate a version in English language.</li>
  <li><tt>ark:12345/ax20315.svg</tt> could indicate a Scalable Vector Graphics (SVG) version.</li>
  <li><tt>ark:12345/ax20315.en.svg</tt> and <tt>ark:12345/ax20315.svg.en</tt> could indicate a Scalable Vector Graphics (SVG) version.</li>
</ul>
<t>This specification does not define the concrete semantics of the VariantPath; a NAA SHOULD document the semantic of the ARK it assigns and SHOULD make this documentation accessible to users that dereference the ARK (for example, by including an hyperlink that points to the policy of the NAA in assinging ARKs which in turn describes the semantics of the VariantPath).</t>
<t>The use of qualifiers is entirely optional. It is RECOMMENDED that a Basic ARK without qualifiers is used to identify a generic resource (independent of media type and perhaps language). A qualifier MAY be used to identify specific variants that could be short-lived as the preferred media type and languages change in the span of decades and centuries.</t>
</section>

<section>
<name>Name Mapping Authority (NMA)</name>
<t>A Name Mapping Authority is an agent that provides a dereference service for a set of ARKs; this service MAY be an ARK resolver operated by the NMA (see below) or it MAY be any other suitable means. Example: A NMA could operate a library that lends physical copies of the books identified by the ARKs it services.</t>
<t>Ideally all NMAs that service a given ARK would provide the same service. This could fail to be the case in practice because of technical limitations or political reasons, for example:</t>
<ul>
  <li>A publisher of books could be a NAA that assigns an ARK to each of its books and simultaneously be a NMA that operates an ARK resolver for the ARKs it assigned. Suppose that one book of this publisher became censored within its country; the publisher then would discontinue dereference service for the ARK of that book. A NMA operating in a different country (say, a memory institution) could provide service for that ARK.</li>
  <li>A space agency could assign an ARK for a composite high resolution visible image of the surface of Earth. An independent organization could be a NMA for that ARK and offer access to that image in different media types, different resolutions, and different formats.</li>
</ul>
</section>

<section anchor="inflections">
<name>Inflections</name>
<t>Inflections are variations of a Basic ARK obtained by adding a URI query. The question sign that introduces the URI query is part of the inflection. If there is no URI query, the inflection is considered the empty string. The inflections of an ARK are meant to provide information and services related to its referent. The ARK system reserves the inflection <tt>?info</tt> to request metadata about the referent of an ARK and the association of the ARK with its referent, including any relevant persistence statement.</t>
<t>Example: If <tt>ark:12345/ax20315</tt> is the ARK of a PDF document then <tt>ark:12345/ax20315?info</tt> and <tt>https://n2t.net/ark:12345/ax20315?info</tt> can be expected by the user to resolve to a web page with metainformation about the PDF document: Title, author, date of creation and last modification, a statement of persistence (if applicable) by the NAA or NMAH and others. The latter ARK can be entered in a web browser by an user seeking an assurance that the ARK <tt>https://n2t.net/ark:12345/ax20315</tt> will resolve indefinitelly to this PDF document in order to use the ARK to cite the document in print.</t>
<t>A NMAH SHOULD implement the <tt>?info</tt> inflection with the semantics described in this document. <tt>?info</tt> MUST NOT be used for a different purpose. If a NMAH provides additional inflections, it SHOULD publicly document what they are and their meanings and make this information available to the users of its ARKs.</t>
<t><tt>?</tt> and <tt>??</tt> are reserved for a possible standard meaning in a future revision of this specification. In prior drafts the inflection <tt>?</tt> was recommended to provide metadata about the referent of the ARK and the inflection <tt>??</tt> was recommended to provide information about the assignment of the ARK to its referent including a persistence statement (if applicable). It is RECOMMENDED that a ARK resolver gives the inflections <tt>?</tt> and <tt>??</tt> the same semantics as <tt>?info</tt> until and if it is redefined in a future version.</t>
</section>
</section>

<section>
<name>Syntax</name>
<t>The syntax of the ARK scheme is described in the context of Internationalized Resource Identifiers (IRIs). For ARKs as URIs the only difference that only ASCII characters are allowed.</t>
<t>The core of the ARK system are Basic ARKs. Extended ARKs are the set of all strings allowed under the <tt>ark</tt> IRI scheme. Every Basic ARK is an Extended ARK. The syntax of the URI and IRI systems allow identifiers with the <tt>ark</tt> scheme that do not met the <tt>extended-ARK</tt> production rule; those character strings are not ARKs of any type; we call them pseudo-ARKs.</t>
<t>The production rules <tt>ifragment</tt>, <tt>iquery</tt>, <tt>iunreserved</tt>, <tt>pct-encoded</tt> and <tt>scheme</tt> are taken from <xref target="IRIs" format="default"/>.</t>
<sourcecode>ARK = Extended-ARK / Embedded-ARK
Extended-ARK = Basic-ARK ["?" iquery] ["#" ifragment]
Basic-ARK = ~"ark:" ["/"] NAAN "/" Name [Qualifier]
NAAN = 1*(Base29-char / pct-encoded)
Base29-char = DIGIT / "b" / "c" / "d" / "f" /
              "g" / "h" / "j" / "k" / "m" /
              "n" / "p" / "q" / "r" / "s" /
              "t" / "v" / "w" / "x" / "z"
Name = 1*Name-char
Name-char = ARK-unreserved / "-" / pct-encoded / iunreserved
ARK-unreserved = DIGIT / ALPHA / "=" / "~" /
                 "*" / "+" / "@" / "_" / "$"
Qualifier = ComponentPath / VariantPath / ComponentPath VariantPath
ComponentPath = 1*("/" 1*Name-char)
VariantPath = 1*("." 1*Name-char)</sourcecode>
<t>It is RECOMMENDED that applications do not generate Extended ARKs longer than 255 Unicode codepoints. Where a Basic ARK or an Extended ARK is expected, applications MUST NOT impose a limit on length of less than 255 codepoints (that is, Basic ARKs and Extended ARKs of 255 codepoints or shorter MUST NOT be rejected by any conforming application on the basis of length). Applications MAY support only URIs and therefore reject Extended ARKs that include non-ASCII characters.</t>

<section>
<name>Embedded ARKs</name>
<t>Extended ARKs MAY be embedded as a part of another IRI (URIs are a subset of IRIs). The main application is to couple an extended ARK with a HTTP resolver to make the ARK dereferenceable by ordinary web tools without any additional requirement on the part to the user. Embedded ARKs MUST match the <tt>embedded-ARK</tt> production rule below. The production rules <tt>iauthority</tt>, <tt>isegment</tt>, <tt>isegment-nz</tt>, <tt>scheme</tt> and <tt>query</tt> are taken from <xref target="IRIs" format="default"/>.</t>
<sourcecode>Embedded-ARK = prefix Extended-ARK
prefix = scheme ":" ["/" isegment-nz *("/" isegment)] /
         scheme "://" iauthority *("/" isegment)</sourcecode>
<t>An Extended ARK combined with the <tt>prefix</tt> of an ARK resolver is an Embedded ARK. Other specification MAY extend the set of Embedded ARKs. The set of Embedded ARK (as defined by the aggregate of all specifications of the Internet) is thus open ended.</t>
</section>
</section>

<section>
<name>Non-ASCII characters</name>
<t>As an IRI scheme, the ARK scheme allows for non-ASCII Unicode characters. It is RECOMMENDED that ARKs minted for new resources use only ASCII characters. Note that ARK normalization always percent-encodes non-ASCII characters. Security issues related to Unicode are mentioned in <xref target="security" format="default"/>.</t>
<t>ARK normalization always percent-encodes non-ASCII characters, thus leaving a longer identifier. For example, ARK normalization maps the ARK <tt>ark:12345/4–±—Ñ3—Ö1</tt> to <tt>ark:12345/4%D0%B1%D1%843%D1%851</tt>.</t>

<section>
<name>Rationale</name>
<t>Percent-encoded characters have long been allowed in the ARK system. Internationalized Resource Identifiers (IRIs) allow non-ASCII characters to be used transparently in IRIs via a mapping to percent-encoded characters. Applications widely implement this mapping; in specific, most web browsers. Forbidding non-ASCII characters in ARKs would have been a moot point because browsers would still allow non-ASCII characters in pseudo-ARKs via the transparent IRI-to-URI mapping. Thus, a decision was made to allow non-ASCII characters in this specification and recommend against them. The only way to reliably disallow non-ASCII characters where ARKs are expected would have been to forbid percent-encoded characters outside ASCII so that the IRI-to-URI mapping always yields invalid ARKs. However this would have broken backward compatibility with previous versions of the ARK scheme which allow percent-encoded characters without restriction.</t>
</section>

<section>
<name>Avoiding Latin characters</name>
<t>It may be desirable to avoid Latin characters in a a text written in a different script. In principle, resources in a fixed language that uses a script other than the Latin script could be assigned an opaque persistent identifier with characters in their native script. For example, a scientific journal that publishes articles in Russian language could assign persistent identifiers like <tt>ark:12345/4–±—Ñ3—Ö1</tt> to its articles. This comes with an inconvenience for users of non-Cyrillic scripts; they will have more difficulty manually entering this ARK. Therefore, it is RECOMMENDED to avoid this practice.</t>
<t>Instead it is RECOMMENDED that a NAA that wants to avoid Latin characters in its identifiers mints ARKs from only decimal characters (‚Äú<tt>0</tt>‚Äù-‚Äú<tt>9</tt>‚Äù). Decimal characters are present in most keyboard layouts and are familiar to people around the world more so than the Latin script. The Latin characters in the ‚Äú<tt>ark</tt>‚Äù substring at the start of ARKs is unavoidable as long as IRIs are used; IRIs do not allow for non-ASCII characters in the scheme. In hypertext, ARKs can be published with the ‚ÄúARK‚Äù part transliterated into the native script, with the rest of the identifier linked to an Embedded ARK. For example, in Russian one can write ‚Äú–ê–†–ö: <tt>12345/437719</tt>‚Äù where <tt>12345/437719</tt> is an hyperlink to <tt>https://n2t.net/12345/437719</tt>.</t>
</section></section>

<section>
<name>Normalization</name>
<t>Normalization is defined for Extended ARKs. Given an Extended ARK, the following algorithm produces an Exended ARK in normal form. The domain of this algorithm is only Extended ARKs as described in this specification. This algorithm is explicitly undefined for strings other than Extended ARKs.</t>
<ol>
  <li>Convert the scheme to lowercase.</li>
  <li>If the ARK starts with ‚Äú<tt>ark:/</tt>‚Äù then replace that portion with ‚Äú<tt>ark:</tt>‚Äù.</li>
  <li>
    Transform the substring other than the initial ‚Äú<tt>ark:</tt>‚Äù, the query (incl. question mark) and fragment (incl. hash symbol) as follows:
    <ol>
      <li>Decode all percent-encoded characters that after decoding would match the <tt>ARK-unreserved</tt> production rule.</li>
      <li>Delete all instances of ‚Äú<tt>-</tt>‚Äù (U+002D).</li>
      <li>Percent-encode all non-ASCII characters.</li>
      <li>If there is a <tt>VariantPath</tt> then separate it into individual matches of <tt>suffix</tt>, sort by lexicographical order according to codepoint without decoding any remaining percent-encoded characters, delete identical suffixes and join the remaining suffixes in that order; substitute the original <tt>VariantPath</tt> with this result.</li>
    </ol>
  </li>
  <li>In the query and fragment: Decode all percent-encoded characters that match the <tt>unreserved</tt> rule in <xref target="URIs" format="default"/>. Percent-encode all non-ASCII characters.</li>
</ol>
<t>Note that the normalization algorithm decodes all percent-encoded instances of ‚Äú<tt>-</tt>‚Äù in the step of URI syntax-based normalization. Those hyphens are subsequently removed. Therefore, Basic ARKs that differ only by insertion or removal of ‚Äú<tt>-</tt>‚Äù are equivalent.</t>
<t>ARKs are said to be equivalent if they have the same normal form.</t>
<t><strong>Theorem 1.</strong> ARK equivalency is an equivalence relation.</t>
<t><strong>Theorem 2.</strong> An extended ARK is a Basic ARK if and only if its normal form is a Basic ARK.</t>
<t>The set of Extended ARKs that have the same normal form identify exactly the same resource (this is part of the ARK system independent of any NAA-specific policy in assigning ARKs). Agents MUST NOT declare conflicting assignations for equivalent ARKs; doing so is an error.</t>
</section>

<section>
<name>Resolution</name>
<t>A resolver is an application accessible under a dereferenceable URI scheme that provides a suitable representation for ARKs under its scope. Resolvers MAY use any suitable URI scheme. This specification only describes HTTP resolvers. Other specifications MAY describe additional methods to resolve an ARK. A resolution request is the process of using an ARK resolver to dereference an ARK.</t>
<t>Every NAA MUST declare at time of registration at least 1 prefix under which it intends to run an authoritative ARK resolver for its NAAN. Every NAA MUST send a request to the ARK Maintenance Agency <xref target="ARK_agency" format="default"/> when necessary to keep the set of its authoritative resolvers up to date. The official list of allocated NAANs and their authoritative resolvers is <xref target="registry" format="default"/>.</t>
<t>Any method of ARK resolution SHOULD be able to distinguish whether the representation obtained is a representation <em>of</em> the resource identified by the ARK or a representation <em>related</em> to the resource identified by the ARK. This distinction is made because it is necessary for resources referenced in the Semantic Web. See <xref target="cool_URIs" format="default"/>.</t>

<section>
<name>HTTP resolvers</name>
<t>A HTTP resolver is one that is accessible through the <tt>http</tt> or <tt>https</tt> scheme. The <tt>prefix</tt> of an HTTP resolver MUST match the <tt>http-resolver-prefix</tt> production rule. A HTTP resolver MUST serve HTTP requests for URIs beginning with its corresponding <tt>prefix</tt>.</t>
<t>Given the semantics of the HTTP protocol, resolution is only directly applicable to Extended ARKs with no URI fragment. The fragment, if present, has semantics given by the media type of the response obtained (if any) for resolving the corresponding ARK without the fragment.</t>
<t>ARKs that contain non-ASCII characters must be percent-encoded <em>before</em> resolution because the <tt>request-uri</tt> in the HTTP protocol only allows URIs (not proper IRIs). The constraints on length limitations apply to the URI resulting after this percent-encoding.</t>
<sourcecode>http-resolver-prefix = (~"http" / ~"https") "://"
                       authority path-abempty
request-uri = prefix "/" request-core ["?" query]</sourcecode>
<t>URI queries are used for inflections; their semantics and requirements are described in <xref target="inflections" format="default"/>.</t>
<t>Clients of the HTTP resolver MUST set <tt>request-core</tt> in the HTTP request to a Basic ARK. Servers MAY respond with an error status code for requests with a <tt>request-core</tt> that is not a Basic ARK.</t>
<t>A HTTP ARK resolver MUST treat equally all resolution requests for Extended ARKs with the same normal form with the exception that it MAY reject some Extended ARKs on the basis that they are too long.</t>
<t>The official resolver for the ARK system has <tt>prefix</tt> equal to <tt>https://n2t.net</tt> and is operated by <xref target="ARK_agency" format="default"/>.</t>

<section>
<name>Allowable length limits</name>
<t>The following ARKs MUST NOT be rejected on the basis that they are too long:</t>
<ol>
  <li>Any Extended ARK with a total length less or equal than 255 characters.</li>
  <li>Any Extended ARK that has a Basic ARK part with length less or equal than 255 characters whose inflection is empty, <tt>?</tt>, <tt>??</tt> or <tt>?info</tt>.</li>
</ol>
<t>When a HTTP ARK resolver declines to serve a request for resolution on the basis of length it MUST reply with the HTTP status code 414.</t>
<t>Note that the length limit is with respect to the length of Extended ARKs, not the Embedded ARKs used to query an ARK resolver. Internal processing may differ provided these constraints is satisfied. Example: A resolution request for <tt>ark:12345/c3700931</tt> must be treated the same as if it was for <tt>ark:12345/c370-0931</tt> or <tt>ark:/12-345/c37-009-31--</tt>. A HTTP ARK resolver MAY return an error code for requests to resolve something that is not an Extended ARK.</t>
</section>

<section>
<name>Semantics of server response</name>
<t>If the request is for an Embedded ARK with no inflection, the reply of the resolver is to be interpreted according to the semantics of HTTP with the considerations specific to the ARK system described in this section. Note that these considerations do not apply in the case of an inflected ARK because then the request is not for the referent of the ARK, but for associated metadata instead as described in section <xref target="inflections" format="default"/>.</t>
<ul>
  <li>The HTTP status code 301, 302, 307 and 308 signify that the referent of the ARK is available at the URI indicated by the <tt>Location</tt> header. If the <tt>Vary</tt> header is present in the response, then this location in specific to the parameters indicated by the semantics of the <tt>Vary</tt> header. A HTTP ARK resolver MUST use HTTP status code 302 or 307 instead of 301 or 308 because ARK resolves provide a <em>temporary</em> location for the referent of the ARK, not a permanent relocation.</li>
  <li>The HTTP status code 303 signifies that a resource <em>related</em> to the referent of the ARK is tentatively available at the URI indicated by the <tt>Location</tt> header.</li>
  <li>The HTTP status code 404 signifies that this resolver does not possess a location for the referent of the ARK.</li>
  <li>The resolver SHOULD reply with HTTP status code 400 if the <tt>request-part</tt> is not a Basic ARK and the server is unwilling to process it. Note that this status code is not specific for the aforementioned condition; the HTTP semantics allow it to be used for other types of errors unrelated to the ARK system.</li>
</ul>
<t>When resolution of an ARK results in a chain of redirects (HTTP status code 301, 302, 303, 307 and 308 MUST be recognized as redirects) followed by a success response which is not a redirect (HTTP status code 200, 204, 206, 226 and 304 MUST be recognized as success), if <em>any</em> redirection has status code 303, then the resource at the final location is considered <em>related</em> to the ARK resolved, otherwise the resource at the final location <em>is</em> the referent of the ARK resolved and the representation obtained is a representation <em>of</em> this referent. When a chain of redirects is followed by an error (HTTP status codes 400-599 MUST be recognized as error) this specification does not specify any semantics; therefore, it is unspecified whether the error is of the referent of the ARK or of the resolution of the ARK. Additional responses MAY be recognized as redirect and success or handled the same way as HTTP status code 303 provided this is consistent with the relevant specifications.</t>
<t>This specification does not define any semantics for HTTP request with an URI corresponding to a HTTP ARK resolver that is not an Embedded ARK. ARK resolvers MAY provide other services under request URIs that are not Embedded ARKs.</t>
</section>

<section>
<name>Reference resolution algorithm</name>
<t>The following algorithm MAY be used to resolve an ARK using a HTTP resolver. Other algorithms ‚Äìwhether custom or described in a specification‚Äì MAY be used instead. If a standard defines an additional resolution procedure it SHOULD follow the same intent as the reference resolution algorithm changing only technical details necessary to adapt to the respective protocols it employs.</t>
<t>The reference algorithm presented below is designed to distinguish between information resources and non-information resources identified by an ARK by making use of HTTP status codes as described in <xref target="cool_URIs" format="default"/>.</t>
<ul>
  <li>The Extended ARK to be resolved.</li>
  <li>The prefix of the ARK resolver. If none is specified by the user, the client that resolves the ARK SHOULD default to <tt>https://n2t.net</tt>.</li>
  <li>How many redirection are to be tolerated. MUST be at least 5.</li>
  <li>The HTTP method to use for resolution. MUST be either GET or HEAD.</li>
</ul>
<t>The description of the <strong>ARK reference resolution algorithm</strong> follows.</t>
<t>Set <tt>URI</tt> to the Embedded ARK formed with the prefix of the ARK resolver specified and the Extended ARK to be resolved. Set <tt>max_redirects</tt> to the number specified by the user. Set <tt>method</tt> to the symbol <tt>GET</tt> or <tt>HEAD</tt> as specified by the user. Set state to the symbol <tt>direct</tt>. Then while <tt>max_redirects</tt> is 0 or more:</t>
<ul>
  <li>If <tt>URI</tt> is not an address with <tt>http</tt> or <tt>https</tt> scheme the algorithm ends with success. Otherwise send a HTTP request to the resource identified by <tt>URI</tt> using HTTP method <tt>method</tt>; if sending this request fails then return failure.</li>
  <li>Dispatch based on the HTTP status code obtained:
    <ul>
      <li>If the HTTP status code was 301, 302, 303, 307 or 308 then set <tt>URI</tt> to the URI indicated in the <tt>Location</tt> HTTP header. If that HTTP header is missing or not a valid URI, then return failure. If the HTTP status was 303 then set state to the symbol <tt>related</tt>.</li>
      <li>If the HTTP status code is 200, 204, 206, 226 or 304 then the algorithm finishes with success. If <tt>state</tt> is <tt>direct</tt> then the ARK is located at URI and the representation obtained is a representation of the resourced identified by the ARK. If <tt>state</tt> is <tt>related</tt> then URI identifies a resource related to the resource identified by the ARK and the representation obtained is related to the resource identified by the ARK.</li>
      <li>If the HTTP status code is in the range 400 to 599 then return failure.</li>
      <li>If the HTTP status code does not match any rule bove then the behavior is implementation-defined.</li>
    </ul>
  </li>
  <li>Decrement <tt>max_redirects</tt> by 1.</li>
</ul>
<t>If the above loop ends because <tt>max_redirects</tt> reached a negative value, return failure.</t>
</section>

<section>
<name>Official ARK HTTP resolver</name>
<t>The ARK Maintenance Agency <xref target="ARK_agency" format="default"/> operates an ARK HTTP resolver at <tt>https://n2t.net/</tt>. This resolver can resolve any ARK that is globally resolvable by redirecting to the local ARK resolver as stated in <xref target="registry" format="default"/>.</t>
</section></section></section>

<section anchor="security">
<name>Security considerations</name>
<t>General security considerations of communication within computer networks apply. Ideally resolvers SHOULD be reachable via a secure means. For the case of HTTP resolvers this means using HTTP over TLS. The possibility of connecting securely to an HTTP resolver SHOULD be announced by using the <tt>https</tt> URI scheme in the NMAH. If the resolver is also available under plain HTTP directly over TCP then it SHOULD use HTTP Strict Transport Security (see <xref target="HSTS" format="default"/>) to direct users to contact the server securely in the future.</t>
<t>The ARK system allows for resolution of identifiers. Many of the security implications of DNS apply. As with any resolution system, a malicious agent can operate an ARK resolver and return undesired responses. Using any ARK resolver requires trust that it will return an honest answer or error message and not a malicious answer analogous to DNS hijacking. Using the ARK system in any way requires some trust in the ARK Maintenance Agency. There is little additional trust required in using the official ARK resolver which is operated by the ARK Maintenance Agency. It is RECOMMENDED that users use the official ARK resolver to resolve ARKs for which there is no particular reason to use another resolver.</t>

<section>
<name>Non-ASCII characters</name>
<t>The ARK scheme allows non-ASCII Unicode characters in the part assigned by NAAs. See <xref target="Unicode_security" format="default"/> and Section 8 in <xref target="IRIs" format="default"/> for security implications. The NAAN is always limited to ASCII characters. If a NAA allows a non-trusted party to assign ARKs under its NAAN it SHOULD limit the character set allowed to avoid homoglyph attacks and misplaced formatting characters. An application that displays ARKs can avoid most Unicode-related security problems by displaying ARKs in normalized form which only uses ASCII characters. Applications that expect an ARK and allow non-ASCII characters MUST be prepared for inputs with control or formatting characters inserted maliciously and either reject the input or percent-encode the problematic characters. The production rules of IRIs forbid characters in the range <tt>U+0000</tt>-<tt>U+001F</tt>, <tt>U+007F</tt>-<tt>U+009F</tt> which are control characters.</t>

<section>
<name>Bidi formatting characters</name>
<t>The IRI specification states in prose (<xref target="IRIs" format="default"/>, p. 18): ‚ÄúIRIs MUST NOT contain bidirectional formatting characters (LRM, RLM, LRE, RLE, LRO, RLO, and PDF).‚Äù. The set of bidirectional formatting characters is open-ended; therefore it is not possible to forbid all future bidirectional formatting characters in a fixed syntax other than by forbidding unallocated codepoints. For example, <tt>U+2066</tt> (left-to-right isolate) and <tt>U+2067</tt> (right-to-left isolate) were added in Unicode 6.3.0 after the IRI standard was written. Applications MUST avoid passing characters with unknown semantics to other applications. E.g: a program with a command-line interface that handles IRIs should avoid sending unescaped bidi formatting characters in IRIs to the terminal becuase they can garble the following text, unrelated to the IRI. Web software MAY place IRIs that can potentially contain formatting characters inside a <tt>bidi</tt> XHTML element to limit the effect of bidi formatting characters to the IRI.</t>
</section></section></section>

<section>
<name>URI scheme registration request</name>
<t><strong>Scheme name:</strong> <tt>ark</tt><br/>
<strong>Status:</strong> permanent<br/>
<strong>Applications/protocols that use this scheme name:</strong> Existing ARK resolvers including the central resolver <eref target="https://n2t.net/"/>. Existing NAAs registered in <xref target="registry" format="default"/>.<br/>
<strong>Contact:</strong> Mario Xerxes Castel√°n Castro (Ksenia) regarding this specification; The ARK Maintenance Agency <xref target="ARK_agency" format="default"/> regarding the ARK system in general.<br/>
<strong>Change controller:</strong> ARK Maintenance Agency <xref target="ARK_agency" format="default"/>.<br/>
<strong>References:</strong> This document.</t>
</section>

</middle>
  <back>
   <references>
      <name>References</name>
      <reference anchor="ABNF">
        <front>
          <title>Augmented BNF for Syntax Specifications</title>
          <seriesInfo name="DOI" value="10.17487/RFC5234"/>
          <seriesInfo name="RFC" value="5234"/>
          <author initials="D." fullname="Dave Crocker" surname="Crocker"/>
          <author initials="P." fullname="Paul Overell" surname="Overell"/>
          <date year="2008"/>
        </front>
      </reference>
      <reference anchor="ARK_agency" target="https://arks.org/">
        <front>
          <title>ARK Maintenance Agency web site</title>
          <author fullname="ARK Maintenance Agency"/>
          <date/>
        </front>
      </reference>
      <reference anchor="cool_URIs" target="https://www.w3.org/TR/cooluris/">
        <front>
          <title>Cool URIs for the Semantic Web</title>
          <author fullname="W3C"/>
          <date year="2008"/>
        </front>
      </reference>
      <reference anchor="HSTS">
        <front>
          <title>HTTP Strict Transport Security (HSTS)</title>
          <seriesInfo name="DOI" value="10.17487/RFC6797"/>
          <seriesInfo name="RFC" value="6797"/>
          <author initials="J." fullname="Jeff Hodges" surname="Hodges"/>
          <author initials="C." fullname="Collin Jackson" surname="Jackson"/>
          <author initials="A." fullname="Adam Barth" surname="Barth"/>
          <date year="2012"/>
        </front>
      </reference>
      <reference anchor="IRIs">
        <front>
          <title>Internationalized Resource Identifiers (IRIs)</title>
          <seriesInfo name="DOI" value="10.17487/RFC3987"/>
          <seriesInfo name="RFC" value="3987"/>
          <author initials="M." fullname="Martin D√ºrst" surname="D√ºrst"/>
          <author initials="M." fullname="Michel Suignard" surname="Suignard"/>
          <date year="2005"/>
        </front>
      </reference>
      <reference anchor="Kunze_ARK" target="https://n2t.net/ark:13030/c7cv4br18" xml:base="https://xml2rfc.tools.ietf.org/public/rfc/bibxml/reference.RFC.2119.xml">
        <front>
          <title>The ARK Identifier Scheme</title>
          <author initials="K." fullname="John Kunze" surname="Kunze"/>
          <date year="2008"/>
        </front>
      </reference>
      <reference anchor="req_words">
        <front>
          <title>Key words for use in RFCs to Indicate Requirement Levels</title>
          <seriesInfo name="DOI" value="10.17487/RFC2119"/>
          <seriesInfo name="RFC" value="2119"/>
          <author initials="S." fullname="Scott Bradner" surname="Bradner">
            <organization/>
          </author>
          <date year="1997"/>
        </front>
      </reference>
      <reference anchor="registry" target="https://n2t.net/e/pub/naan_registry.txt">
        <front>
          <title>Name Assigning Authority Number (NAAN) Registry</title>
          <author fullname="ARK Maintenance Agency"/>
          <date/>
        </front>
      </reference>
      <reference anchor="resrv_domains">
        <front>
          <title>Special-Use Domain Names</title>
          <seriesInfo name="DOI" value="10.17487/RFC6761"/>
          <seriesInfo name="RFC" value="6761"/>
          <author initials="S." fullname="Stuart Cheshire" surname="Cheshire"/>
          <author initials="M." fullname="Marc Krochmal" surname="Krochmal"/>
          <date year="2013"/>
        </front>
      </reference>
      <reference anchor="Unicode_security" target="http://www.unicode.org/reports/tr36/tr36-15.html">
        <front>
          <title>Unicode Technical Report #36: Unicode Security Considerations, revision 15</title>
          <author initials="M." fullname="Mark Davis" surname="Davis"/>
          <author initials="M." fullname="Michel Suignard" surname="Suignard"/>
          <date year="2014"/>
        </front>
      </reference>
      <reference anchor="URIs">
        <front>
          <title>Uniform Resource Identifier (URI): Generic Syntax</title>
          <seriesInfo name="DOI" value="10.17487/RFC3986"/>
          <seriesInfo name="RFC" value="3986"/>
          <author initials="T." fullname="Tim Berners-Lee" surname="Berners-Lee"/>
          <author initials="R.T." fullname="Roy T. Fielding" surname="Fielding"/>
          <author initials="L." fullname="Larry Masinter" surname="Masinter"/>
          <date year="2005"/>
        </front>
      </reference>
      <reference anchor="webarch" target="https://www.w3.org/TR/webarch/">
        <front>
          <title>Architecture of the World Wide Web, Volume One</title>
            <author>
              <organization>W3C</organization>
            </author>
          <date year="2004"/>
        </front>
      </reference>
   </references>
  </back>
</rfc>

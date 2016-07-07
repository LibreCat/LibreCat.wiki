The existing data schema is defined in the `catmandu.schemas.yml` file (at time of writing it is available only in the `dev` branch). The schema contains the following entities: award, publication, researcher, department, project, research group.

## award

| machine name | data type | description |
| --- | --- | --- |
| _id | string | |
| _version | string or integer | |
| sort_id | string | |
| oldid | string | |
| award_id | string, pattern: "^AW[0-9]+$" | Award identifier |
| rec_type | string, enumeration: "preis", "auszeichnung", "akademie", "record" | Record type |
| date_created | string | |
| date_updated | string | |
| title | string | |
| title_en | string | |
| norm_title | string | |
| description | string | |
| description_en | string | |
| url | string | |
| proof | string | |
| year | string, pattern: "^[0-9]{4}$" | |
| comment | string | |
| department | object | |
|  &nbsp; department._id | string or integer | |
|  &nbsp; department.name | string | |
| einrichtung | object | |
| einrichtung.name | string | |
| einrichtung._id | string | |
| other_university | string | |
| uni_member | string or integer | |
| former_member | string, enumeration: "ja", "nein", "emeritiert", "in Rente" | |
| extern | string or integer | |
| organization | string | |
| honoree | object | |
| honoree.first_name | string | |
| honoree.last_name | string | |
| honoree.full_name | string | |
| honoree.title | string | |

## publication

| machine name | data type | description |
| --- | --- | --- |
| _id | string ("^[0-9]+$") or integer | |
| type | string, enumeration: "original", "book", "book_editor", "book_chapter", "review", "conference_abstract", "conference_editor", "conference", "dissertation", "encyclopedia_article", "journal_article", "journal_editor", "newspaper_article", "patent", "preprint", "report", "translation", "translation_chapter", "working_paper", "bi_dissertation", "research_data" | |
| date_created | string | |
| date_submitted | string | |
| date_updated | string | |
| doi | string, pattern: ^10[.][0-9]{4,}(?:[.][0-9]+)*/(?:(?!["&'<>])\S)+$ | |
| author | object | |
| author.first_name | string | |
| author.last_name | string | |
| author.full_name | string | |
| title | string | |
| alternativeTitle | string | |
| publication | string | |
| publication_identifier | object | |
| publication_identifier.issn | string, pattern: '^[0-9]{4}-[0-9]{3}[0-9Xx]$' | |
| publication_status | string, enumeration: "draft", "submitted", "accepted", "inpress", "epub_ahead", "published" | |
| pubmedID | string (pattern: '^[0-9]+$') or integer | |
| quality_controlled | boolean or integer (0 or 1) or string ("0" or "1") | |
| status | string, enumeration: "new", "submitted", "public", "returned", "private" | |
| department | array or object | |
| department._id | string (pattern: "^[0-9]+$") or integer | |
| department.tree._id | string (pattern: "^[0-9]+$") or integer | |
| year | string (pattern: "^[0-9]+$") or integer | |
| abtract | array of objects | |
| abtract.lang | string, enumeration: "nl", "eng", "fr", "de" | |
| abtract.text | string | |
| language | array of enumerations (iso: "nl", name: "Dutch"; iso: "eng", name: "English"; iso: "fr", name: "French"; iso: "de", name: "German") | |

## researcher

| machine name | data type | description |
| --- | --- | --- |
| _id | string ("^[0-9]+$") or integer | |
| account_status | string, enumeration: "active", "inactive" | |
| account_type | string | |
| password | string | |
| login | string | |
| email | string, format: email | |
| first_name | string | |
| last_name | string | |
| full_name | string | |
| department | array | |
| department._id | string ("^[0-9]+$") or integer | |
| citation | object | |
| citation.ama | string | |
| citation.apa | string | |
| citation.apa_indent | string | |
| citation.aps | string | |
| citation.bio1 | string | |
| citation.default | string | |
| citation.dgps | string | |
| citation.ewi | string | |
| citation.frontShortTitle | string | |
| citation.frontiers | string | |
| citation.harvard1 | string | |
| citation.ieee | string | |
| citation.lncs | string | |
| citation.mla | string | |
| citation.pub | string | |
| citation.sfb882 | string | |
| citation.wels | string | |
| creator | object | |
| creator.login | string | |
| external_id | object | |
| external_id.isi | string ("^[0-9]+$") | |
| external_id.pmid | string ("^[0-9]+$") or integer | |
| intvolume | string | |
| isi | string | |
| issue | string | |
| marked | boolean or integer (0 or 1) or string ("0" or "1") | |
| page | string ("^[0-9]+(-[0-9]+)?$") | |
| pmid | string ("^[0-9]+$") or integer | |

## department

| machine name | data type | description |
| --- | --- | --- |
| _id | string ("^[0-9]+$") or integer | |
| display | string | |
| layer | integer | |
| name | string | |
| tree | array | |
| tree._id | string ("^[0-9]+$") or integer | |

## project

| machine name | data type | description |
| --- | --- | --- |
| _id | string ("^P[0-9]+$") | |
| name | string | |
| acronym | string | |
| alternative_name | string | |
| url | string, format: uri | |
| grant_number | string | |
| psp_element | string | |
| description | string | |
| start_date | string, format: date | |
| end_date | string, format: date | |
| date_created | string, format: date-time | |
| date_updated | string, format: date-time | |
| affiliation | string | |
| owner | array | |
| owner.first_name | string | |
| owner.last_name | string | |
| designated_editor | array | |
| designated_editor.first_name | string | |
| designated_editor.last_name | string | |
| principal_investigator | array | |
| principal_investigator.first_name | string | |
| principal_investigator.last_name | string | |
| uni_member | array | |
| uni_member.first_name | string | |
| uni_member.last_name | string | |
| cooperator | array of string | |
| funder | array of string | |
| call_identifier | string | |
| funded | boolean or integer (0 or 1) or string ("0" or "1") | |

## research_group

| machine name | data type | description |
| --- | --- | --- |
| _id | string (pattern: "^RG[0-9]+$") | |
| name | string | |
| acronym | string | |
| start_date | string | |
| end_date | string | |
| date_created | string | |
| date_updated | string | |
| affiliation | string | |
| department | array | |
| department._id | string ("^[0-9]+$") or integer | |

The existing data schema is defined in the `catmandu.schemas.yml` file (at time of writing it is available only in the `dev` branch). The schema contains the following entities: award, publication, researcher, department, project, research group.

## award

| machine name | data type | description |
| --- | --- | --- |
| _id | string | Award identifier |
| _version | string or integer | Award version |
| sort_id | string | Sortable identifier |
| oldid | string | Old identifier |
| award_id | string, pattern: "^AW[0-9]+$" | Award identifier |
| rec_type | string, enumeration: "preis", "auszeichnung", "akademie", "record" | Record type |
| date_created | string | The date the record is created |
| date_updated | string | The date the record was last updated |
| title | string | Award title |
| title_en | string | Award title in English |
| norm_title | string | Normalized title |
| description | string | Description |
| description_en | string | Description in English |
| url | string | URL |
| proof | string | |
| year | string, pattern: "^[0-9]{4}$" | Year of award |
| comment | string | Comment |
| department | object | Department |
|  \&nbsp; &nbsp; department._id | string or integer | Department identifier |
|  \&nbsp; &nbsp; department.name | string | Department name |
| einrichtung | object | |
| &nbsp; &nbsp; einrichtung.name | string | |
| &nbsp; &nbsp; einrichtung._id | string | |
| other_university | string | Name of another university involved in the award |
| uni_member | string or integer | |
| former_member | string, enumeration: "ja", "nein", "emeritiert", "in Rente" | |
| extern | string or integer | |
| organization | string | Organization involved in the award |
| honoree | object | |
| &nbsp; &nbsp; honoree.first_name | string | First name |
| &nbsp; &nbsp; honoree.last_name | string | Last name |
| &nbsp; &nbsp; honoree.full_name | string | Full name |
| &nbsp; &nbsp; honoree.title | string | Title |

## publication

| machine name | data type | description |
| --- | --- | --- |
| _id | string ("^[0-9]+$") or integer | Publication identifier |
| type | string, enumeration: "original", "book", "book_editor", "book_chapter", "review", "conference_abstract", "conference_editor", "conference", "dissertation", "encyclopedia_article", "journal_article", "journal_editor", "newspaper_article", "patent", "preprint", "report", "translation", "translation_chapter", "working_paper", "bi_dissertation", "research_data" | Publication type |
| date_created | string | |
| date_submitted | string | |
| date_updated | string | |
| doi | string, pattern: ^10[.][0-9]{4,}(?:[.][0-9]+)*/(?:(?!["&'<>])\S)+$ | DOI |
| author | object | Author |
| &nbsp; &nbsp; author.first_name | string | Author's first name|
| &nbsp; &nbsp; author.last_name | string | Author's last name |
| &nbsp; &nbsp; author.full_name | string | Author's full name |
| title | string | Publication title |
| alternativeTitle | string | Alternative title |
| publication | string | |
| publication_identifier | object | Publication identifier |
| &nbsp; &nbsp; publication_identifier.issn | string, pattern: '^[0-9]{4}-[0-9]{3}[0-9Xx]$' | ISSN identifier |
| publication_status | string, enumeration: "draft", "submitted", "accepted", "inpress", "epub_ahead", "published" | Publication status |
| pubmedID | string (pattern: '^[0-9]+$') or integer | PubMed identifier |
| quality_controlled | boolean or integer (0 or 1) or string ("0" or "1") | Flag of quality control |
| status | string, enumeration: "new", "submitted", "public", "returned", "private" | Record status |
| department | array or object | Department |
| &nbsp; &nbsp; department._id | string (pattern: "^[0-9]+$") or integer | Department identifier (reference to the department table) |
| &nbsp; &nbsp; department.tree._id | string (pattern: "^[0-9]+$") or integer | Department's hierarchical tree |
| year | string (pattern: "^[0-9]+$") or integer | Pulication year |
| abtract | array of objects | Abstract |
| &nbsp; &nbsp; abtract.lang | string, enumeration: "nl", "eng", "fr", "de" | Language of the abstract |
| &nbsp; &nbsp; abtract.text | string | The content of abstract |
| language | array of enumerations (iso: "nl", name: "Dutch"; iso: "eng", name: "English"; iso: "fr", name: "French"; iso: "de", name: "German") | Language of publication |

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
| &nbsp; &nbsp; department._id | string ("^[0-9]+$") or integer | Department identifier |
| citation | object | |
| &nbsp; &nbsp; citation.ama | string | |
| &nbsp; &nbsp; citation.apa | string | Citation in APA style |
| &nbsp; &nbsp; citation.apa_indent | string | |
| &nbsp; &nbsp; citation.aps | string | |
| &nbsp; &nbsp; citation.bio1 | string | |
| &nbsp; &nbsp; citation.default | string | |
| &nbsp; &nbsp; citation.dgps | string | |
| &nbsp; &nbsp; citation.ewi | string | |
| &nbsp; &nbsp; citation.frontShortTitle | string | |
| &nbsp; &nbsp; citation.frontiers | string | |
| &nbsp; &nbsp; citation.harvard1 | string | |
| &nbsp; &nbsp; citation.ieee | string | |
| &nbsp; &nbsp; citation.lncs | string | |
| &nbsp; &nbsp; citation.mla | string | |
| &nbsp; &nbsp; citation.pub | string | |
| &nbsp; &nbsp; citation.sfb882 | string | |
| &nbsp; &nbsp; citation.wels | string | |
| creator | object | |
| &nbsp; &nbsp; creator.login | string | |
| external_id | object | |
| &nbsp; &nbsp; external_id.isi | string ("^[0-9]+$") | |
| &nbsp; &nbsp; external_id.pmid | string ("^[0-9]+$") or integer | |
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
| &nbsp; &nbsp; tree._id | string ("^[0-9]+$") or integer | |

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
| &nbsp; &nbsp; designated_editor.first_name | string | |
| &nbsp; &nbsp; designated_editor.last_name | string | |
| principal_investigator | array | |
| &nbsp; &nbsp; principal_investigator.first_name | string | |
| &nbsp; &nbsp; principal_investigator.last_name | string | |
| uni_member | array | |
| &nbsp; &nbsp; uni_member.first_name | string | |
| &nbsp; &nbsp; uni_member.last_name | string | |
| cooperator | array of string | |
| funder | array of string | |
| call_identifier | string | |
| funded | boolean or integer (0 or 1) or string ("0" or "1") | |

## research_group

| machine name | data type | description |
| --- | --- | --- |
| _id | string (pattern: "^RG[0-9]+$") | Research group identifier |
| name | string | Name of research group |
| acronym | string | Acronym |
| start_date | string | |
| end_date | string | |
| date_created | string | |
| date_updated | string | |
| affiliation | string | |
| department | array | Departments involved |
| &nbsp; &nbsp; department._id | string ("^[0-9]+$") or integer | The department identifier|

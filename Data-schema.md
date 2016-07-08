The existing data schema is defined in the `catmandu.schemas.yml` file (at time of writing it is available only in the `dev` branch). The schema contains the following entities: award, publication, researcher, department, project, research group.

## award

| machine name | data type | description | mandatory |
| --- | --- | --- | --- |
| _id | string ("^AW[0-9]+$") | Award identifier | Y |
| _version | string or integer | Award version |  |
| sort_id | string | Sortable identifier |  |
| oldid | string | Old identifier |  |
| award_id | string ("^AW[0-9]+$") | Award identifier |  |
| rec_type | string, enumeration: <ul type="square"><li>"preis"</li><li>"auszeichnung"</li><li>"akademie"</li><li>"record"</li></ul> | Record type | Y |
| date_created | string (date-time) | The date the record is created |  |
| date_updated | string (date-time) | The date the record was last updated |  |
| title | string | Award title | Y |
| title_en | string | Award title in English |  |
| norm_title | string | Normalized title |  |
| description | string | Description |  |
| description_en | string | Description in English |  |
| url | string (uri) | URL |  |
| proof | string | |  |
| year | string ("^[0-9]{4}$") | Year of award |  |
| comment | string | Comment |  |
| department | object | Department |  |
| &mdash;department._id | string ("^[0-9]+$") or integer | Department identifier |  |
| &mdash;department.name | string | Department name |  |
| einrichtung | object | |  |
| &mdash;einrichtung.name | string | |  |
| &mdash;einrichtung._id | string | |  |
| other_university | string | Name of another university involved in the award |  |
| uni_member | string ("0" or "1") or integer | |  |
| former_member | string, enumeration: <ul type="square"><li>"ja"</li><li>"nein"</li><li>"emeritiert"</li><li>"in Rente"</li></ul> | Former member |  |
| extern | string or integer | |  |
| organization | string | Organization involved in the award |  |
| honoree | object | |  |
| &mdash;honoree.first_name | string | First name |  |
| &mdash;honoree.last_name | string | Last name |  |
| &mdash;honoree.full_name | string | Full name |  |
| &mdash;honoree.title | string | Title |  |

## publication

| machine name | data type | description | mandatory |
| --- | --- | --- | --- |
| _id | string ("^[0-9]+$") or integer | Publication identifier | Y |
| type | string, enumeration: <ul type="square"><li>"original"</li><li>"book"</li><li>"book_editor"</li><li>"book_chapter"</li><li>"review"</li><li>"conference_abstract"</li><li>"conference_editor"</li><li>"conference"</li><li>"dissertation"</li><li>"encyclopedia_article"</li><li>"journal_article"</li><li>"journal_editor"</li><li>"newspaper_article"</li><li>"patent"</li><li>"preprint"</li><li>"report"</li><li>"translation"</li><li>"translation_chapter"</li><li>"working_paper"</li><li>"bi_dissertation"</li><li>"research_data"</li></ul> | Publication type | Y |
| creator | object | Creator |  |
| &mdash;creator.login | string | Creator's login name |  |
| date_created | string (date-time) | Record creation date | Y |
| date_submitted | string (date-time) | ?not in use? |  |
| date_updated | string (date-time) | Record last update date | Y |
| doi | string ("^10[.][0-9]{4,}(?:[.][0-9]+)*/(?:(?!["&'<>])\S)+$") | DOI |  |
| author | object | Author | Y |
| &mdash;author.first_name | string | Author's first name | Y |
| &mdash;author.last_name | string | Author's last name | Y |
| &mdash;author.full_name | string | Author's full name | Y |
| editor | object | Editor | Y (in case of editor) |
| &mdash;editor.first_name | string | Editor's first name | Y |
| &mdash;editor.last_name | string | Editor's last name | Y |
| &mdash;editor.full_name | string | Editor's full name | Y |
| corporate_editor | array of string | Corporate editors |  |
| title | string | Publication title | Y |
| alternative_title | string | Alternative title |  |
| publication | string | Title of host publication |  |
| publication_identifier | object | Publication identifier |  |
| &mdash;publication_identifier.issn | string ("^[0-9]{4}-[0-9]{3}[0-9Xx]$") | ISSN identifier |  |
| publication_status | string, enumeration: <ul type="square"><li>"draft"</li><li>"submitted"</li><li>"accepted"</li><li>"inpress"</li><li>"epub_ahead"</li><li>"published"</li></ul> | Publication status |  |
| pubmedID | string ("^[0-9]+$") or integer | PubMed identifier |  |
| quality_controlled | boolean or integer (0 or 1) or string ("0" or "1") | Flag of quality control |  |
| status | string, enumeration: <ul type="square"><li>"new"</li><li>"submitted"</li><li>"public"</li><li>"returned"</li><li>"private"</li></ul> | Record status |  |
| department | array of objects | Department |  |
| &mdash;department._id | string ("^[0-9]+$") or integer | Department identifier (reference to the department table) | Y |
| &mdash;department.tree._id | string ("^[0-9]+$") or integer | Department's hierarchical tree |  |
| year | string ("^[0-9]+$") or integer | Publication year | Y |
| abstract | array of objects | Abstract |  |
| &mdash;abstract.lang | string, enumeration: <ul type="square"><li>"nl"</li><li>"eng"</li><li>"fr"</li><li>"de"</li></ul> | Language of the abstract |  |
| &mdash;abstract.text | string | The content of abstract |  |
| language | array of enumerations <ul type="square"><li>iso: "nl", name: "Dutch"</li><li>iso: "eng", name: "English"</li><li>iso: "fr", name: "French"</li><li>iso: "de", name: "German"</li></ul> | Language of publication |  |
| publisher| string | Publisher |  |
| place | string | Place of publication |  |
| intvolume | string | ??? |  |
| volume | string | Volume |  |
| issue | string | Issue number |  |
| page | string ("^[0-9]+(-[0-9]+)?$") | Page number |  |
| external_id | object | External identifier |  |
| &mdash;external_id.isi | string | Web of Science  identifier |  |
| &mdash;external_id.pmid | string | PubMed identifier |  |
| &mdash;external_id.inspire | string | Inspire identifier |  |
| &mdash;external_id.arxiv | string | Arxiv identifier |  |
| &mdash;external_id.pihillister | string | Phillister identifier |  |
| &mdash;external_id.ahf | string | ??? identifier |  |
| &mdash;external_id.opac | string | Opac identifier |  |
| &mdash;external_id.scoap3 | string | ??? identifier |  | 
| &mdash;external_id.unknown | string | Unknown source identifier |  |
| file | array of objects | File uploads |  |
| &mdash;access_level | string, enumeration: <ul type="square"><li>"open_access"</li><li>"local"</li><li>"closed"</li><li>"request"</li></ul> | Access level | Y |
| &mdash;content_type | string | MIME Type | Y |
| &mdash;creator | string | User name | Y |
| &mdash;date_created | string (date-time) | Upload date | Y |
| &mdash;date_updated | string (date-time) | Last modification date | Y |
| &mdash;file_id | integer | Persistent File Id | Y |
| &mdash;file_name | string | File name | Y |
| &mdash;file_size | integer | File size | Y |
| &mdash;open_access | integer | ??? | Y |
| &mdash;relation | string, enumeration: <ul type="square"><li>"main_file"</li><li>"confirmation"</li><li>"table_of_contents"</li><li>"erratum"</li><li>"supplementary_material"</li><li>"other"</li><li>"hidden"</li></ul> | Relation upload to main record | Y |
| citation | object | Citation |  |
| &mdash;citation.ama | string | Citation is AMA (American Medical Association) style |  |
| &mdash;citation.apa | string | Citation in APA (American Psychological Association) style |  |
| &mdash;citation.apa_indent | string | Citation in indented APA style |  |
| &mdash;citation.aps | string | Citation in APA (American Psychological Society) style |  |
| &mdash;citation.bio1 | string | |  |
| &mdash;citation.default | string | |  |
| &mdash;citation.dgps | string | Citation in DGPS (Deutsche Gesellschaft für Psychologie) style |  |
| &mdash;citation.ewi | string | |  |
| &mdash;citation.frontShortTitle | string | |  |
| &mdash;citation.frontiers | string | Citation in Frontiers journals style |  |
| &mdash;citation.harvard1 | string | Citation in "Harvard Reference format 1" style |  |
| &mdash;citation.ieee | string | Citation in IEEE (Institute of Electrical and Electronics Engineers) style |  |
| &mdash;citation.lncs | string | |  |
| &mdash;citation.mla | string | Citation in MLA (Modern Language Association) style |  |
| &mdash;citation.pub | string | |  |
| &mdash;citation.sfb882 | string | |  |
| &mdash;citation.wels | string | |  |

## researcher

| machine name | data type | description | mandatory |
| --- | --- | --- | --- |
| _id | string ("^[0-9]+$") or integer | Researcher identifier | Y |
| account_status | string, enumeration: <ul type="square"><li>"active"</li><li>"inactive"</li></ul> | Account status | Y |
| account_type | string ("^\S+$") | Account type | Y |
| password | string ("^\S+$") | Password |  |
| login | string ("^\S+$") | Login name |  |
| email | string (email) | Email address |  |
| first_name | string | First name | Y |
| last_name | string | Last name | Y |
| full_name | string | Full name | Y |
| department | array | Department |  |
| &mdash;department._id | string ("^[0-9]+$") or integer | Department identifier |  |

## department

| machine name | data type | description | mandatory |
| --- | --- | --- | --- |
| _id | string ("^[0-9]+$") or integer | Department identifier | Y |
| display | string | Displayed name |  |
| layer | integer | |  |
| name | string | Name |  |
| tree | array | Hierarchical structure | Y |
| &mdash;tree._id | string ("^[0-9]+$") or integer | Parent department |  |

## project

| machine name | data type | description | mandatory |
| --- | --- | --- | --- |
| _id | string ("^P[0-9]+$") | Project identifier | Y |
| name | string | Project name | Y |
| acronym | string | Project acronym |  |
| alternative_name | string | Project's alternative name |  |
| url | string, format: uri | Project's URL |  |
| grant_number | string | Grant number |  |
| psp_element | string | |  |
| description | string | Description of the project |  |
| start_date | string, format: date | Starting date |  |
| end_date | string, format: date | Ending date |  |
| date_created | string, format: date-time | The record creation date |  |
| date_updated | string, format: date-time | The record's last modification date |  |
| affiliation | string | Project's affiliation |  |
| owner | array | Project's owners |  |
| &mdash;owner.first_name | string | First name of project owner |  |
| &mdash;owner.last_name | string | Last name of project owner |  |
| designated_editor | array | Designated editor |  |
| &mdash;designated_editor.first_name | string | First name of designated editor |  |
| &mdash;designated_editor.last_name | string | Last name of designated editor |  |
| principal_investigator | array | Principal investigators |  |
| &mdash;principal_investigator.first_name | string | First name of principal investigator |  |
| &mdash;principal_investigator.last_name | string | Last name of principal investigator |  |
| uni_member | array | Participating university members |  |
| &mdash;uni_member.first_name | string | First name of participant |  |
| &mdash;uni_member.last_name | string | Last name of participant |  |
| cooperator | array of string | Cooperating partner |  |
| funder | array of string | Funding agency |  |
| call_identifier | string | Identifier of the call |  |
| funded | boolean or integer (0 or 1) or string ("0" or "1") | Flag of funding status |  |

## research_group

| machine name | data type | description | mandatory |
| --- | --- | --- | --- |
| _id | string ("^RG[0-9]+$") | Research group identifier | Y |
| name | string | Name of research group | Y | 
| acronym | string | Acronym |  |
| start_date | string | The research group's starting date |  |
| end_date | string | The research group's ending date |  |
| date_created | string | The record's date of creation |  |
| date_updated | string | The record's last modification date |  |
| affiliation | string | Affiliation of the research group |  |
| department | array | Departments involved |  |
| &mdash;department._id | string ("^[0-9]+$") or integer | The department identifier|  |

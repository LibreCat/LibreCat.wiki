The existing data schema is defined in the `catmandu.schemas.yml` file (at time of writing it is available only in the `dev` branch). The schema belows contains the following entities: award, publication, researcher, department, project, research group. 

{*Generated on Wed Jul 13 12:02:06 2016  by  bin/schema2markdown.pl*}
## award

| machine name | data type | description | mandatory |
| --- | --- | --- | --- |
| _id | string (^AW[0-9]+$) | Award identifier | Y |
| _version | string or integer | Award version |  |
| award_id | string (^AW[0-9]+$) | Award identifier |  |
| comment | string | Comment |  |
| date_created | string | Record creation time |  |
| date_updated | string | Record creation time |  |
| department | array | Department |  |
| -department._id | string or integer | Department name | Y |
| -department.name | string | Department identifier |  |
| description | string | Description |  |
| description_en | string | Description in English |  |
| einrichtung | array | ??? |  |
| -einrichtung._id | string | ??? |  |
| -einrichtung.name | string | ??? |  |
| extern | string or integer | ??? |  |
| former_member | string <ul type="square"><li>ja</li><li>nein</li><li>emeritiert</li><li>in Rente</li></ul> | Former member |  |
| honoree | array | ??? |  |
| -honoree.first_name | string | ??? | Y |
| -honoree.full_name | string | ??? | Y |
| -honoree.last_name | string | ??? | Y |
| -honoree.title | string | ??? |  |
| norm_title | string | Normalized title |  |
| oldid | string | Old identifier |  |
| organization | string | Organization involved in the award |  |
| other_university | string | Name of another university involved in the award |  |
| proof | string | ??? |  |
| rec_type | string <ul type="square"><li>preis</li><li>auszeichnung</li><li>akademie</li><li>record</li></ul> | Record type | Y |
| sort_id | string | Sortable identifier |  |
| title | string | Award title | Y |
| title_en | string | Award title in English |  |
| uni_member | string or integer | ??? |  |
| url | string | URL |  |
| year | string (^[0-9]{4}$) | Year of award |  |

## department

| machine name | data type | description | mandatory |
| --- | --- | --- | --- |
| _id | string or integer | Department identifier | Y |
| display | string | Displayed name |  |
| layer | integer | ??? |  |
| name | string | Department name |  |
| tree | array | Hierarchical structure | Y |
| -tree._id | string or integer | Parent department |  |

## project

| machine name | data type | description | mandatory |
| --- | --- | --- | --- |
| _id | string (^P[0-9]+$) | Project identifier | Y |
| acronym | string | Project acronym |  |
| affiliation | string | Project's affiliation |  |
| alternative_name | string | Project's alternative name |  |
| call_identifier | string | Identifier of the call |  |
| cooperator | array | Cooperating partner |  |
| date_created | string | The record creation date |  |
| date_updated | string | The record's last modification date |  |
| description | string | Description of the project |  |
| designated_editor | array | Designated editor |  |
| -designated_editor.first_name | string | Designated editor first name |  |
| -designated_editor.last_name | string | Designated editor last name |  |
| end_date | string | Ending date |  |
| funded | boolean or integer or string | Flag of funding status |  |
| funder | array | Funding agency |  |
| grant_number | string | Grant number |  |
| name | string | Project name | Y |
| owner | array | Project's owners |  |
| -owner.first_name | string | Project's owners first name |  |
| -owner.last_name | string | Project's owners last name |  |
| principal_investigator | array | Principal investigators |  |
| -principal_investigator.first_name | string | Principal investigators first name |  |
| -principal_investigator.last_name | string | Principal investigators last name |  |
| psp_element | string | ??? |  |
| start_date | string | Starting date |  |
| uni_member | array | Participating university members |  |
| -uni_member.first_name | string | Participating university members first name |  |
| -uni_member.last_name | string | Participating university members last name |  |
| url | string | Project's URL |  |

## publication

| machine name | data type | description | mandatory |
| --- | --- | --- | --- |
| _id | string or integer | Publication identifier | Y |
| abstract | array | Abstract |  |
| -abstract.lang | string <ul type="square"><li>ara</li><li>chi</li><li>cze</li><li>dan</li><li>dut</li><li>eng</li><li>fin</li><li>fre</li><li>ger</li><li>gre</li><li>heb</li><li>hrv</li><li>hun</li><li>ice</li><li>ita</li><li>jpn</li><li>kor</li><li>lat</li><li>lav</li><li>mon</li><li>nor</li><li>other</li><li>pol</li><li>por</li><li>rum</li><li>rus</li><li>spa</li><li>srp</li><li>swe</li><li>tur</li></ul> | Abstract used language |  |
| -abstract.text | string | Abstract content |  |
| alternative_title | array | Alternative title |  |
| author | array | Author |  |
| -author.first_name | string | Author first name |  |
| -author.full_name | string | Author full name |  |
| -author.last_name | string | Author last name |  |
| citation | object | Citation |  |
| -citation.ama | string | Citation in AMA (American Medical Association) style |  |
| -citation.apa | string | Citation in APA (American Psychological Association) style |  |
| -citation.apa_indent | string | Citation in indented APA style |  |
| -citation.aps | string | Citation in APA (American Psychological Society) style |  |
| -citation.bio1 | string | ??? |  |
| -citation.default | string | ??? |  |
| -citation.dgps | string | Citation in DGPS (Deutsche Gesellschaft fur Psychologie) style |  |
| -citation.ewi | string | ??? |  |
| -citation.frontShortTitle | string | ??? |  |
| -citation.frontiers | string | Citation in Frontiers journals style |  |
| -citation.harvard1 | string | Citation in 'Harvard Reference format 1' style |  |
| -citation.ieee | string | Citation in IEEE (Institute of Electrical and Electronics Engineers) style |  |
| -citation.lncs | string | ??? |  |
| -citation.mla | string | Citation in MLA (Modern Language Association) style |  |
| -citation.pub | string | ??? |  |
| -citation.sfb882 | string | ??? |  |
| -citation.wels | string | ??? |  |
| corporate_editor | array | Corporate editors |  |
| creator | object | Creator |  |
| -creator.login | string | Creator user name |  |
| date_created | string | Record creation date |  |
| date_submitted | string | ?not in use? |  |
| date_updated | string | Record last update date |  |
| department | array | Department |  |
| -department._id | string or integer | Department identifier | Y |
| -department.tree | array | Hierarchical structure | Y |
| -tree._id | string or integer | Parent department |  |
| doi | string | DOI |  |
| editor | array | Editor |  |
| -editor.first_name | string | Author first name |  |
| -editor.full_name | string | Author full name |  |
| -editor.last_name | string | Author last name |  |
| external_id | object | External identifier |  |
| -external_id.ahf | string | ??? |  |
| -external_id.arxiv | string | Arxiv identifier |  |
| -external_id.inspire | string | Inspire identifier |  |
| -external_id.isi | string | Web of Science identifier |  |
| -external_id.opac | string | Opac identifier |  |
| -external_id.pmid | string | PubMed identifier |  |
| -external_id.scoap3 | string | ??? |  |
| -external_id.unknown | string | Unknown source identifier |  |
| file | array | File uploads |  |
| -file.access_level | string <ul type="square"><li>open_access</li><li>local</li><li>closed</li><li>request</li></ul> | Access level | Y |
| -file.content_type | string | MIME Type | Y |
| -file.creator | string | User name | Y |
| -file.date_created | string | Upload date | Y |
| -file.date_updated | string | Last modification date | Y |
| -file.file_id | integer | Persistent File Id | Y |
| -file.file_name | string | File name |  |
| -file.file_size | integer | File size |  |
| -file.open_access | integer | ??? | Y |
| -file.relation | string <ul type="square"><li>main_file</li><li>confirmation</li><li>table_of_contents</li><li>erratum</li><li>supplementary_material</li><li>other</li><li>hidden</li></ul> | Relation upload to main record | Y |
| intvolume | string | ??? |  |
| issue | string | Issue number |  |
| language | array | Language of publication |  |
| -language.iso | string <ul type="square"><li>ara</li><li>chi</li><li>cze</li><li>dan</li><li>dut</li><li>eng</li><li>fin</li><li>fre</li><li>ger</li><li>gre</li><li>heb</li><li>hrv</li><li>hun</li><li>ice</li><li>ita</li><li>jpn</li><li>kor</li><li>lat</li><li>lav</li><li>mon</li><li>nor</li><li>other</li><li>pol</li><li>por</li><li>rum</li><li>rus</li><li>spa</li><li>srp</li><li>swe</li><li>tur</li></ul> | ISO language code |  |
| page | string | Page number |  |
| place | string | Place of publication |  |
| publication | string | Title of host publication |  |
| publication_identifier | object | Publication identifier |  |
| -publication_identifier.eisbn | array | electronic ISBN number |  |
| -publication_identifier.eissn | array | electonic ISSN number |  |
| -publication_identifier.isbn | array | ISBN number |  |
| -publication_identifier.issn | array | ISSN number |  |
| publication_status | string <ul type="square"><li>draft</li><li>submitted</li><li>accepted</li><li>inpress</li><li>epub_ahead</li><li>published</li></ul> | Publication status |  |
| publisher | string | Publisher |  |
| pubmedID | string or integer | PubMed identifier |  |
| quality_controlled | boolean or integer or string | Flag of quality control |  |
| status | string <ul type="square"><li>new</li><li>submitted</li><li>public</li><li>returned</li><li>private</li></ul> | Record status |  |
| title | string | Publication title | Y |
| type | string <ul type="square"><li>original</li><li>book</li><li>book_editor</li><li>book_chapter</li><li>review</li><li>conference_abstract</li><li>conference_editor</li><li>conference</li><li>dissertation</li><li>encyclopedia_article</li><li>journal_article</li><li>journal_editor</li><li>newspaper_article</li><li>patent</li><li>preprint</li><li>report</li><li>translation</li><li>translation_chapter</li><li>working_paper</li><li>bi_dissertation</li><li>research_data</li></ul> | Publication type | Y |
| volume | string | Volume |  |
| year | string or integer | Publication year | Y |

## research_group

| machine name | data type | description | mandatory |
| --- | --- | --- | --- |
| _id | string (^RG[0-9]+$) | Research group identifier | Y |
| acronym | string | Acronym |  |
| affiliation | string | Affiliation of the research group |  |
| date_created | string | The research group's ending date |  |
| date_updated | string | The record's last modification date |  |
| department | array | Departments involved |  |
| -department._id | string or integer | The department identifier |  |
| end_date | string | The research group's ending date |  |
| name | string | Name of research group | Y |
| start_date | string | The research group's starting date |  |

## researcher

| machine name | data type | description | mandatory |
| --- | --- | --- | --- |
| _id | string or integer | Researcher identifier | Y |
| account_status | string <ul type="square"><li>active</li><li>inactive</li></ul> | Account status | Y |
| account_type | string (^\S+$) | Account type | Y |
| department | array | Department |  |
| -department._id | string or integer | Department identifier |  |
| email | string | Email address |  |
| first_name | string | First name | Y |
| full_name | string | Full name | Y |
| last_name | string | Last name | Y |
| login | string (^\S+$) | Login name |  |
| password | string (^\S+$) | Password |  |
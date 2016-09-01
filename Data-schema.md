The existing data schema is defined in the `catmandu.schemas.yml` file. The schemas belows contains the following entities: award, publication, researcher, department, project, research group. All provides data types reflect the input validation of the web forms and should be treated as a "loose", "good enough" validation when the web forms are a free text field and as a strict, exact validation when the forms use a selection.

Use the command line tool 'bin/librecat' to generate this documentation:

    $ bin/librecat schemas markdown

Or to view the JSON schema of one entity:

    $ bin/librecat schemas get publication


{*Generated on Thu Jul 14 11:53:30 2016 by 'bin/librecat schemas markdown'*}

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
| -department._id | string or integer | Department identifier | Y |
| description | string | Description |  |
| description_en | string | Description in English |  |
| einrichtung | array | ??? |  |
| -einrichtung._id | string or integer | ??? |  |
| -einrichtung.name | string | ??? |  |
| extern | boolean or integer or <ul type="square"><li>0</li><li>1</li></ul> | ??? |  |
| former_member | string | Former member |  |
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
| rec_type |  <ul type="square"><li>preis</li><li>auszeichnung</li><li>akademie</li><li>record</li></ul> | Record type | Y |
| sort_id | string | Sortable identifier |  |
| title | string | Award title | Y |
| title_en | string | Award title in English |  |
| uni_member | <ul type="square"><li>0</li><li>1</li></ul> or integer | ??? |  |
| url | string | URL |  |
| year | string (^[0-9]{4}$) | Year of award |  |

## department

| machine name | data type | description | mandatory |
| --- | --- | --- | --- |
| _id | string or integer | Department identifier | Y |
| display | string | Displayed name |  |
| layer | string or integer | ??? |  |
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
| call_identifier | string or integer | Identifier of the call |  |
| cooperator | array | Cooperating partner |  |
| date_created | string | The record creation date |  |
| date_updated | string | The record's last modification date |  |
| description | string | Description of the project |  |
| designated_editor | array | Designated editor |  |
| -designated_editor.first_name | string | Designated editor first name |  |
| -designated_editor.last_name | string | Designated editor last name |  |
| end_date | string | Ending date |  |
| funded | boolean or integer or <ul type="square"><li>0</li><li>1</li></ul> | Flag of funding status |  |
| funder | array | Funding agency |  |
| grant_number | string or integer | Grant number |  |
| member | array | Participating university members |  |
| -member.first_name | string | Participating university members first name |  |
| -member.last_name | string | Participating university members last name |  |
| name | string | Project name | Y |
| owner | array | Project's owners |  |
| -owner.first_name | string | Project's owners first name |  |
| -owner.last_name | string | Project's owners last name |  |
| principal_investigator | array | Principal investigators |  |
| -principal_investigator.first_name | string | Principal investigators first name |  |
| -principal_investigator.last_name | string | Principal investigators last name |  |
| psp_element | string or integer | ??? |  |
| sc39 | boolean or integer or <ul type="square"><li>0</li><li>1</li></ul> | ??? |  |
| start_date | string | Starting date |  |
| url | string | Project's URL |  |

## publication

| machine name | data type | description | mandatory |
| --- | --- | --- | --- |
| _id | string or integer | Publication identifier | Y |
| abstract | array | Abstract |  |
| -abstract.lang |  <ul type="square"><li>ara</li><li>chi</li><li>cze</li><li>dan</li><li>dut</li><li>eng</li><li>fin</li><li>fre</li><li>ger</li><li>gre</li><li>heb</li><li>hrv</li><li>hun</li><li>ice</li><li>ita</li><li>jpn</li><li>kor</li><li>lat</li><li>lav</li><li>mon</li><li>nor</li><li>other</li><li>pol</li><li>por</li><li>rum</li><li>rus</li><li>spa</li><li>srp</li><li>swe</li><li>tur</li></ul> | Abstract used language |  |
| -abstract.text | string | Abstract content |  |
| alternative_id | array | Returned Record Ids |  |
| alternative_title | array | Alternative title |  |
| applicant | array | Patent applicant |  |
| application_date | string | Patent application date |  |
| application_number | string or integer | Patent application number |  |
| author | array | Author |  |
| -author.first_name | string | Person first name |  |
| -author.full_name | string | Person full name |  |
| -author.last_name | string | Person last name |  |
| cc_license |  <ul type="square"><li>cc_0</li><li>cc_by</li><li>cc_by_sa</li></ul> | Files copyright |  |
| ccs_class | array | Computing Classification System |  |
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
| conference | object | Conference details |  |
| -conference.end_date | string | Conference end date |  |
| -conference.location | string | Conference location |  |
| -conference.name | string | Conference name |  |
| -conference.start_date | string | Conference start date |  |
| corporate_editor | array | Corporate editors |  |
| creator | object | Creator |  |
| -creator.login | string | Creator user name |  |
| date_created | string | Record creation date |  |
| date_submitted | string | ?not in use? |  |
| date_updated | string | Record last update date |  |
| ddc | array | Dewey Decimal Classification |  |
| defense_date | string | Date of dissertation defense |  |
| department | array | Department |  |
| -department._id | string or integer | Department identifier | Y |
| -department.tree | array | Hierarchical structure |  |
| -tree._id | string or integer | Parent department |  |
| document_type |  <ul type="square"><li>bi_dissertation</li><li>book</li><li>book_chapter</li><li>book_editor</li><li>conference</li><li>conference_abstract</li><li>conference_editor</li><li>dissertation</li><li>encyclopedia_article</li><li>journal_article</li><li>journal_editor</li><li>newspaper_article</li><li>patent</li><li>preprint</li><li>report</li><li>research_data</li><li>review</li><li>translation</li><li>translation_chapter</li><li>working_paper</li></ul> |  |  |
| doi | string or integer | DOI |  |
| edition | string or integer | Edition |  |
| editor | array | Editor |  |
| -editor.first_name | string | Person first name |  |
| -editor.full_name | string | Person full name |  |
| -editor.last_name | string | Person last name |  |
| email | string | Email address (of dissertation student) |  |
| extern | boolean or integer or <ul type="square"><li>0</li><li>1</li></ul> | Published while at external organization |  |
| external_id | object | External identifier |  |
| -external_id.ahf | string or integer | ??? |  |
| -external_id.arxiv | string or integer | Arxiv identifier |  |
| -external_id.inspire | string or integer | Inspire identifier |  |
| -external_id.isi | string or integer | Web of Science identifier |  |
| -external_id.opac | string or integer | Opac identifier |  |
| -external_id.pmid | string or integer | PubMed identifier |  |
| -external_id.scoap3 | string or integer | ??? |  |
| -external_id.unknown | string or integer | Unknown source identifier |  |
| file | array | File uploads |  |
| -file.access_level |  <ul type="square"><li>open_access</li><li>local</li><li>closed</li><li>request</li></ul> | Access level | Y |
| -file.content_type | string | MIME Type | Y |
| -file.creator | string | User name | Y |
| -file.date_created | string | Upload date | Y |
| -file.date_updated | string | Last modification date | Y |
| -file.file_id | string or integer | Persistent File Id | Y |
| -file.file_name | string or integer | File name |  |
| -file.file_size | string or integer | File size |  |
| -file.open_access | integer | ??? | Y |
| -file.relation |  <ul type="square"><li>main_file</li><li>confirmation</li><li>table_of_contents</li><li>erratum</li><li>supplementary_material</li><li>other</li><li>hidden</li></ul> | Relation upload to main record | Y |
| genbank | array | GenBank ID |  |
| intvolume | string | ??? |  |
| ipc | string or integer | International patent classification |  |
| ipn | string or integer | Patent publication number |  |
| issue | string or integer | Issue number |  |
| jel | array | Journal of Economic Literature Classification |  |
| keyword | array | Keywords |  |
| language | array | Language of publication |  |
| -language.iso |  <ul type="square"><li>ara</li><li>chi</li><li>cze</li><li>dan</li><li>dut</li><li>eng</li><li>fin</li><li>fre</li><li>ger</li><li>gre</li><li>heb</li><li>hrv</li><li>hun</li><li>ice</li><li>ita</li><li>jpn</li><li>kor</li><li>lat</li><li>lav</li><li>mon</li><li>nor</li><li>other</li><li>pol</li><li>por</li><li>rum</li><li>rus</li><li>spa</li><li>srp</li><li>swe</li><li>tur</li></ul> |  |  |
| locked | boolean or integer or <ul type="square"><li>0</li><li>1</li></ul> | Flag of locked for editing (except for admins) |  |
| message | string or integer | Notes, comments about this record |  |
| msc_class | array | Mathematics Subject Classification |  |
| nasc | array | NASC Seed Stock ID |  |
| original_language | array | Language of original publication |  |
| -original_language.iso |  <ul type="square"><li>ara</li><li>chi</li><li>cze</li><li>dan</li><li>dut</li><li>eng</li><li>fin</li><li>fre</li><li>ger</li><li>gre</li><li>heb</li><li>hrv</li><li>hun</li><li>ice</li><li>ita</li><li>jpn</li><li>kor</li><li>lat</li><li>lav</li><li>mon</li><li>nor</li><li>other</li><li>pol</li><li>por</li><li>rum</li><li>rus</li><li>spa</li><li>srp</li><li>swe</li><li>tur</li></ul> |  |  |
| pacs_class | array | Physics and Astronomy Classification Scheme |  |
| page | string or integer | Page number |  |
| place | string | Place of publication |  |
| popular_science | boolean or integer or <ul type="square"><li>0</li><li>1</li></ul> | Flag of popular science |  |
| project | array | Related projects |  |
| -project._id | string (^P[0-9]+$) | Project identifier | Y |
| -project.name | string | Project name |  |
| publication | string | Title of host publication |  |
| publication_date | string or integer | Date of publication (patent/newpaper) |  |
| publication_identifier | object | Publication identifier |  |
| -publication_identifier.eisbn | array | electronic ISBN number |  |
| -publication_identifier.eissn | array | electonic ISSN number |  |
| -publication_identifier.isbn | array | ISBN number |  |
| -publication_identifier.issn | array | ISSN number |  |
| publication_status |  <ul type="square"><li>draft</li><li>submitted</li><li>accepted</li><li>inpress</li><li>epub_ahead</li><li>published</li></ul> | Publication status |  |
| publisher | string | Publisher |  |
| pubmedID | string or integer | PubMed identifier |  |
| quality_controlled | boolean or integer or <ul type="square"><li>0</li><li>1</li></ul> | Flag of quality control |  |
| related_material | object | Links to related materials |  |
| -related_material.link | array | Related external links |  |
| --related_material.link.description | string |  |  |
| --related_material.link.relation |  <ul type="square"><li>main_file</li><li>table_of_contents</li><li>erratum</li><li>supplementary_material</li><li>research_data</li><li>software</li><li>earlier_version</li><li>later_version</li><li>contains</li><li>published_in</li><li>dissertation_contains</li><li>part_of_dissertation</li><li>old_edition</li><li>new_edition</li><li>continues</li><li>is_continued_by</li><li>popular_science</li><li>research_paper</li><li>translation</li><li>original</li><li>other</li><li>cites</li><li>is_cited_by</li><li>confirmation</li><li>hidden</li></ul> |  |  |
| --related_material.link.url | string | URL to related document |  |
| -related_material.record | array | Related records |  |
| --related_material.record.id | string or integer | Identifier of related document |  |
| --related_material.record.relation |  <ul type="square"><li>main_file</li><li>table_of_contents</li><li>erratum</li><li>supplementary_material</li><li>research_data</li><li>software</li><li>earlier_version</li><li>later_version</li><li>contains</li><li>published_in</li><li>dissertation_contains</li><li>part_of_dissertation</li><li>old_edition</li><li>new_edition</li><li>continues</li><li>is_continued_by</li><li>popular_science</li><li>research_paper</li><li>translation</li><li>original</li><li>other</li><li>cites</li><li>is_cited_by</li><li>confirmation</li><li>hidden</li></ul> |  |  |
| --related_material.record.status |  <ul type="square"><li>draft</li><li>submitted</li><li>accepted</li><li>inpress</li><li>epub_ahead</li><li>published</li></ul> |  |  |
| report_number | string or integer | Report number |  |
| research_group | array | Research group |  |
| -research_group._id | string (^RG[0-9]+$) | Research group identifier | Y |
| -research_group.name | string | Research group name |  |
| series_title | string | Title of (book) series |  |
| status |  <ul type="square"><li>new</li><li>submitted</li><li>public</li><li>returned</li><li>private</li></ul> | Record status |  |
| supervisor | array | Supervisor |  |
| -supervisor.first_name | string | Person first name |  |
| -supervisor.full_name | string | Person full name |  |
| -supervisor.last_name | string | Person last name |  |
| thematic_area | array | Thematic publication area |  |
| title | string | Publication title | Y |
| translator | array | Translator |  |
| -translator.first_name | string | Person first name |  |
| -translator.full_name | string | Person full name |  |
| -translator.last_name | string | Person last name |  |
| type |  <ul type="square"><li>original</li><li>book</li><li>book_editor</li><li>book_chapter</li><li>review</li><li>conference_abstract</li><li>conference_editor</li><li>conference</li><li>dissertation</li><li>encyclopedia_article</li><li>journal_article</li><li>journal_editor</li><li>newspaper_article</li><li>patent</li><li>preprint</li><li>report</li><li>translation</li><li>translation_chapter</li><li>working_paper</li><li>bi_dissertation</li><li>research_data</li></ul> | Publication type | Y |
| ubi_funded | boolean or integer or <ul type="square"><li>0</li><li>1</li></ul> | Flag of APC co-financed by DFG |  |
| urn | string or integer | Universal Resource Name |  |
| volume | string or integer | Volume |  |
| year | string or integer | Publication year | Y |

## research_group

| machine name | data type | description | mandatory |
| --- | --- | --- | --- |
| _id | string (^RG[0-9]+$) | Research group identifier | Y |
| acronym | string | Acronym |  |
| date_created | string | The research group's ending date |  |
| date_updated | string | The record's last modification date |  |
| department | array | Affiliation of the research group |  |
| -department._id | string or integer | The department identifier |  |
| end_date | string | The research group's ending date |  |
| name | string | Name of research group | Y |
| start_date | string | The research group's starting date |  |

## researcher

| machine name | data type | description | mandatory |
| --- | --- | --- | --- |
| _id | string or integer | Researcher identifier | Y |
| account_status |  <ul type="square"><li>active</li><li>inactive</li></ul> | Account status | Y |
| account_type |  <ul type="square"><li>external</li><li>unib</li></ul> | Account type | Y |
| alias | string | Researcher alias name |  |
| arxiv | string or integer | Researcher arXiv identifier |  |
| authorClaim | string or integer | Researcher authorClaim identifier |  |
| award_admin | boolean or integer or <ul type="square"><li>0</li><li>1</li></ul> | Is this user an award admin? |  |
| data_manager | array | Data manager for departments |  |
| -data_manager._id | string or integer | Department identifier |  |
| date_created | string | The record creation date |  |
| date_updated | string | The record's last modification date |  |
| delegate | array | Delegate for researchers |  |
| department | array | Department |  |
| -department._id | string or integer | Department identifier |  |
| edit_mode |  <ul type="square"><li>normal</li><li>expert</li></ul> | Preferred web form edit mode |  |
| email | string | Email address |  |
| first_name | string | First name | Y |
| full_name | string | Full name | Y |
| googleScholar | string or integer | Researcher Google Scholar identifier |  |
| inspire | string or integer | Researcher Inspire identifier |  |
| last_name | string | Last name | Y |
| login | string (^\S+$) | Login name |  |
| old_first_name | string | Older First name |  |
| old_full_name | string | Older Full name |  |
| old_last_name | string | Older Last name |  |
| orcid | string or integer | Researcher ORCID identifier |  |
| password | string (^\S+$) | Password |  |
| photo | string | Researcher photo URL |  |
| project_reviewer | array | Reviewer for departments |  |
| -project_reviewer._id | string (^P[0-9]+$) | Project identifier |  |
| researcherId | string or integer | Researcher Researcher Id identifier |  |
| reviewer | array | Reviewer for departments |  |
| -reviewer._id | string or integer | Department identifier |  |
| scopusId | string or integer | Researcher Scopus identifier |  |
| style |  <ul type="square"><li>ama</li><li>angewandte-chemie</li><li>apa</li><li>apa_indent</li><li>aps</li><li>bio1</li><li>chicago</li><li>default</li><li>dgps</li><li>frontiers</li><li>harvard1</li><li>ieee</li><li>lncs</li><li>mla</li><li>wels</li></ul> | Preferred citation style |  |
| super_admin | boolean or integer or <ul type="square"><li>0</li><li>1</li></ul> | Is this user a super admin? |  |
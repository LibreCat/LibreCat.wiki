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
| department._id | string or integer | |
| department.name | string | |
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

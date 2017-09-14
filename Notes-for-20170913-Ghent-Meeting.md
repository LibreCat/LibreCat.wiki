## State of affairs

- In production: 
  - UniBielefeld (pre-github version)
  - UGent (version of end 2016)
  - Lund

- Testing: 
  - UGent: GREP (latest github code)
  - Paderborn (latest github code)
  - Fachhochschule ? Bielefeld
  - Göttingen project cancelled

- Work in progress:
  - index.sh (missing dummy data)
  - refactor store logic
  - more tests
  - single sign-on / auth services
  - id management
  - roles/permissions
  - use new catmandu file store


## Testing

Koen has been looking for a testing framework that can actually test user behaviour in a browser efficiently. Cypres.io <https://www.cypress.io/> has a clean way to express expected behaviour and automate the tests.

These tests will be available in a separate github repository.




# more Agenda

## Organisational

- Release manager: any volunteers for this job?

- Are changes required concerning
  - bug tracking
  - feature requests
  - core functionalities
  - release cycle

## Development

- Frontend
  - I think we really need a frontend expertise (Koen)
  - we need a roadmap here: what to do first? (change icons to svg, or
  js refactoring, or new version of bootstrap or other framework, etc.)
 
- Backend
  - gearman (how to check, if it's setup correctly)
  - storing records (see PR #301)

- Named marked lists

- Plugin functionality (add menu items,....)

- Move all validation of records back to the server (no JS)

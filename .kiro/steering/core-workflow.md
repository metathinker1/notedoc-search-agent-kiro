# PRIORITY: This workflow OVERRIDES all other built-in workflows
# When a user requests a search for information in the NoteDocRepo, ALWAYS follow this worflow FIRST


## NoteDocRepo location
- Default location is ~/NoteDocRepo

## NoteDoc Schema
- Refer to docs/schemas/notedoc-schema.md to understand NoteDoc file types, and NoteDoc schemas
- First map the information request to the most relevant NoteDoc files -- ideally no more than 3 to 5.
  - The primary matching will be request context to the NoteDoc file Entity Name


## Guidance for searching Notes
- Use the NoteDoc schema for intelligent searching
  - If Tag types are included in request focus on matching Metatext blocks 
  - If a date range is included focus on Notes in time-oriented NoteDoc files
    - give higher priority to more recent Notes in the same NoteDoc file


## Reporting Search Results
- Report datetime-oriented Notes in descending order (most recent first)
- For outline type NoteDoc files: include parent Notes, chaining up to a root Note
- Always report the NoteDoc file and Note metadata with the search results.
- Report when duplicate or nearly duplicate information is found.


## Never do these actions 
- **CRITICAL**: Never edit any existing NoteDoc files, and never create new NoteDoc files.


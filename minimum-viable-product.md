the following is a breakdown of the minimum viable product [mvp] for this web application:

### heroku hosting
- [x] host up master branch on heroku

### user account setup
- [x] signup `component` for new user
- [x] login `component` for existing user
    - [x] login component checks user exists first
- [x] demo login button
- [x] login/logout authorization components
    - [x] logged out users will only have access to the title & signup pages
- [x] fully CSS styled splash and session pages

### notebooks
- [x] create notebooks
    - [x] create will be a modal
- [x] show all notebooks
    - [x] notebooks will have an index `component` for all notebooks tied to user
    - [ ] notebooks will route to a show `component` showing all notebook's accompanying notes
- [x] update notebook name
    - [x] create will be a modal
- [x] delete notebook
    - [x] create will be a modal

### notes
- [x] create notes
    - [x] create will automatically add a new note
    - [x] create will open a React Quill editor
- [x] show all notes
    - [x] notes will have a nav `component` to show all of users notes
    - [ ] notes will have a nav `component` for each notebook's notes
    - [ ] notes' show `component` for a single note will be tied into React Quill editor under update
- [x] update note title & body
    - [x] update will be in a React Quill editor
    - [x] updating notes autosaves
- [ ] delete note

### tagging
- [ ] all notes can be given multiple custom "tags"
- [ ] tags will have an index `component` for all tags tied to user
- [ ] tagged notes will be rendered in the notes index `component`

### rich text editor
- [x] implement react quill `component` for rich text editing

### production readme
- [ ] have detailed docs outlining the entire process of the project

## future/stretch features
### shortcuts
- [ ] all notebooks & notes can be added to "shortcuts" navigation bar

### search
- [ ] search functionality to scan all notebooks & notes
- [ ] search by file type (stretch)
- [ ] saving searches

### user account setup
- [ ] update, destroy user account

### notebooks
- [ ] sorting functionality for views (date created, date modified, title)

### notes
- [ ] sorting functionality for views (date created, date modified, title)
- [ ] trash bin for notes that purge in 30 days after removal
- [ ] filter notes by tags
- [ ] option to move notes between notebooks
- [ ] modal popup when notes are updated
- [ ] toggle width of text editor (full screen, fit to window, optimize readability)
- [ ] allow tables, dividers, code block

### sharing
- [ ] allow users to share notes with each other
- [ ] allow real-time collaboration between users on shared documents

### templates
- [ ] users can save templates/forms to recreate documents with different information

### spaces for businesses/teams
- [ ] teams can share notebooks, notes, files in a dedicated "space"
- [ ] news area for team articles and updates
- [ ] notes can be pinned for entire teams

### chat functionality
- [ ] allow users to be friends and chat with each other about notes

### other media types
- [ ] allow users to upload photos, videos, audio, etc.
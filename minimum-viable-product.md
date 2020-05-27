the following is a breakdown of the minimum viable product [mvp] for this web application:

### heroku hosting
* host up master branch on heroku

### user account setup
* new account, update account
* login/logout authorization
    -logged out users will only have access to the title & signup pages
* guest/demo login

### notebooks
* create, read, update & destroy notebooks
* notebooks will have an index page 
* notebooks will have a show page with all accompanying notes

### notes
* create, read, update & destroy notes
* make notes belong to notebooks
* notes will have an index page tied into the notebooks show page, and a show page editor

### tagging
* all notebooks & notes can be given multiple custom "tags"
* tagged notebooks & notes can be accessed together in folders by their corresponding tag

### rich text editor
* implement react quill component for rich text editing

### production readme
* have detailed docs outlining the entire process of the project

## future/stretch features
### shortcuts
* all notebooks & notes can be added to "shortcuts" navigation bar

### search
* search functionality to scan all notebooks & notes
* search by file type (stretch)
* saving searches

### user account setup
* update, destroy user account

### notebooks
* sorting functionality for views (date created, date modified, title)

### notes
* sorting functionality for views (date created, date modified, title)
* trash bin for notes that purge in 30 days after removal
* filter notes by tags
* option to move notes between notebooks
* modal popup when notes are updated
* toggle width of text editor (full screen, fit to window, optimize readability)
* allow tables, dividers, code block

### sharing
* allow users to share notes with each other
* allow real-time collaboration between users on shared documents

### templates
* users can save templates/forms to recreate documents with different information

### spaces for businesses/teams
* teams can share notebooks, notes, files in a dedicated "space"
* news area for team articles and updates
* notes can be pinned for entire teams

### chat functionality
* allow users to be friends and chat with each other about notes

### other media types
* allow users to upload photos, videos, audio, etc.

before login: components
* root
  - app
    - navBar
    - main
    - footer

after login:
* root
  - app
    - sideNavBar
    - directory container
    - notebooks
    - react-quill component

* /
  - splash
* /login
  - sessionForm
* /signup
  - sessionForm
* /notebooks
  - notebookForm
* /notebooks/:notebookId
  - notebookShow
* /notes
  - noteForm
* /notes/:noteId
  - noteShow
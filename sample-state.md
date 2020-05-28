```ruby
{
    entities: {
        users: {
            1: {
                id: 1,
                email: "demo@demo.com",
                username: "demoUser",
                firstName: "demo",
                lastName: "user",
                userNotebookIds: [1, 2],
                userNoteIds: [1, 2, 3],
                userTagIds: [1, 2, 3],
            }
        },
        notebooks: {
            1: {
                id: 1,
                name: "my first notebook",
                authorIds: [1],
                noteIds: [1],
                tagIds: [2]
            },
            2: {
                id: 2,
                name: "my first noteworthy book",
                authorIds: [1],
                noteIds: [2,3],
                tagIds: [3]
            }
        },
        notes: {
            1: {
                id: 1,
                title: "first note",
                body: "this is my first note in my first notebook",
                notebookIds: [1],
                tagIds: [1, 2]
            },
            2: {
                id: 2,
                title: "first note",
                body: "this is my first note in my second notebook",
                notebookIds: [2],
                tagIds: []
            },
            3: {
                id: 1,
                title: "second note",
                body: "this is my second note in my second notebook",
                notebookIds: [2],
                tagIds: [3]
            }
        },
        tags: {
            1: {
                id: 1,
                name: "school",
                notebookIds: [],
                noteIds: [1],
            },
            2: {
                id: 2,
                name: "app academy",
                notebookIds: [1],
                noteIds: [1],
            },
            3: {
                id: 1,
                name: "home",
                notebookIds: [2],
                noteIds: [3],
            }
        }
    },
    ui: {
        loading: true/false
    },
    errors: {
        login: ["Incorrect username/password"],
        notebookForm: ["Field cannot be blank"],
        noteForm: ["Field cannot be blank"],
    },
    session: {
        currentUserId: 1
    },
}
```
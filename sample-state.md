```ruby
{
    entities: {
        users: {
            1: {
                id: 1,
                email: "demo@demo.com",
                username: "demoUser",
                first_name: "demo",
                last_name: "user",
                user_notebook_ids: [1, 2],
                user_note_ids: [1, 2, 3],
                user_tag_ids: [1, 2, 3],
            }
        },
        notebooks: {
            1: {
                id: 1,
                name: "my first notebook",
                author_ids: [1],
                note_ids: [1],
                tag_ids: [2]
            },
            2: {
                id: 2,
                name: "my first noteworthy book",
                author_ids: [1],
                note_ids: [2,3],
                tag_ids: [3]
            }
        },
        notes: {
            1: {
                id: 1,
                title: "first note",
                body: "this is my first note in my first notebook",
                notebook_ids: [1],
                tag_ids: [1, 2]
            },
            2: {
                id: 2,
                title: "first note",
                body: "this is my first note in my second notebook",
                notebook_ids: [2],
                tag_ids: []
            },
            3: {
                id: 1,
                title: "second note",
                body: "this is my second note in my second notebook",
                notebook_ids: [2],
                tag_ids: [3]
            }
        },
        tags: {
            1: {
                id: 1,
                name: "school",
                notebook_ids: [],
                note_ids: [1],
            },
            2: {
                id: 2,
                name: "app academy",
                notebook_ids: [1],
                note_ids: [1],
            },
            3: {
                id: 1,
                name: "home",
                notebook_ids: [2],
                note_ids: [3],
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
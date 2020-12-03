This is a sample of how the state might be in the front end of the app

```json
const state = {
  entities: {
    users: {
      1: {
        id: 1,
        fullName: "Baruch Spinoza",
        email: "baruchspi@truth.com",
        projectIds: [1, 2],
      },
      2: {
        id: 2,
        fullName: "Martin Buber",
        email: "tinobuber@aol.com",
        projectIds: [1],
      },
      3: {
        id: 3,
        fullName: "Hannah Arendt",
        email: "HannahA@wat.com",
        projectIds: [2],
      },
    },
    projects: {
      1: {
        id: 1,
        name: "Prove that people are good",
        dueDate: "Wed Dec 02 2021 22:43:20 GMT-0800 (Pacific Standard Time)",
        userIds: [1, 2],
      },
      2: {
        id: 2,
        username: "Define other",
        description:
          "This project is for the purpose of understanding everything that is not me or you if you call yourself me too",
        userIds: [1, 3],
      },
    },
    sections: {
      6: {
        id: 6,
        body: "To do",
        authorId: 2,
        projectId: 2,
      },
      8: {
        id: 8,
        body: "Done",
        authorId: 2,
        projectId: 2,
      },
    },
    tasks: {
      12: {
        id: 12,
        body: "Write an important book on truth",
        assigneeId: 1,
        sectionId: 8,
      },
      13: {
        id: 13,
        body: "Have some quiet time",
        assigneeId: 2,
        sectionId: 6,
      },
    },
    taskCollaborators: {
      12: {
        id: 12,
        body: "Write an important book on truth",
        assigneeId: 1,
        sectionId: 8,
      },
      13: {
        id: 13,
        body: "Have some quiet time",
        assigneeId: 2,
        sectionId: 6,
      },
    },
    fields: {
      12: {
        id: 12,
        body: "Write an important book on truth",
        assigneeId: 1,
        sectionId: 8,
      },
      13: {
        id: 13,
        body: "Have some quiet time",
        assigneeId: 2,
        sectionId: 6,
      },
    },
    tags: {
      12: {
        id: 12,
        body: "Write an important book on truth",
        assigneeId: 1,
        sectionId: 8,
      },
      13: {
        id: 13,
        body: "Have some quiet time",
        assigneeId: 2,
        sectionId: 6,
      },
    },
    favorites: {
      12: {
        id: 12,
        body: "Write an important book on truth",
        assigneeId: 1,
        sectionId: 8,
      },
      13: {
        id: 13,
        body: "Have some quiet time",
        assigneeId: 2,
        sectionId: 6,
      },
    },
  },
  ui: {
    loading: true / false,
    modal: true / false,
  },
  errors: {
    login: ["Incorrect username/password combination"],
    chirpForm: ["Chirp body cannot be blank"],
  },
  session: { currentUserId: 25 },
};
```
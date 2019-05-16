```js
{
  entities: {
    users: {
        1: {
            id: 1,
            username: earthling365,
            photoIds: [11, 12],
            followerIds: [2],
            followingIds: [2]
        },
        2: {
            id: 2,
            username: martian687,
            photoIds: [13],
            followerIds: [1],
            followingIds: [1]
        }
    },
    photos: {
        11: {
            id: 11,
            photoUrl: "https://imageurl.com/photo/1.jpg",
            likerIds: [1, 2],
            commentIds: [21, 22]
        },
        12: {
            id: 12,
            photoUrl: "https://imageurl.com/photo/2.jpg",
            likerIds: [2],
            commentIds: [23]
        },
        13: {
            id: 13,
            photoUrl: "https://imageurl.com/photo/3.jpg",
            likerIds: [1],
            commentIds: []
        }
    },
    comments: {
        21: {
            id: 21,
            authorId: 2,
            body: "EXCELLENT PHOTOGRAPH, NEIGHBOR!"
        },
        22: {
            id: 22,
            authorId: 1,
            body: "Thanks martian687! I took this from my backyard!"
        },
        23: {
            id: 23,
            authorId: 2,
            body: "QUITE THE PHOTOGRAPH, NEIGHBOR!"
        }
    }
  },
  ui: {
    TBD...
  },
  errors: {
    login: ["Invalid username/password"],
    signup: <renders errors from a failed user creation>,
    uploadPhoto: <renders errors from a failed photo upload>,
    comment: <renders errors from a failed comments controller action>
  },
  session: { currentUserId: 1 }
}
```
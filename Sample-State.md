```js
{
  entities: {
    users: {
        1: {
            id: 1,
            username: earthling365,
            postIds: [11, 12],
            followerIds: [2],
            followingIds: [2]
        },
        2: {
            id: 2,
            username: martian687,
            postIds: [13],
            followerIds: [1],
            followingIds: [1]
        }
    },
    posts: {
        11: {
            id: 11,
            photoUrl: "https://imageurl.com/photo/1.jpg",
            title: "Andromeda Galaxy (M31)",
            caption: "A four-pane mosaic with 20 hours of integration time, DSLR",
            likerIds: [1, 2],
            commentIds: [21, 22]
        },
        12: {
            id: 12,
            photoUrl: "https://imageurl.com/photo/2.jpg",
            title: "Dumbbell Nebula (M27)",
            caption: "Two hours of integration, Orion Atlas GEM, ASI290MM, f/5 130mm, 30-second subs",
            likerIds: [2],
            commentIds: [23]
        },
        13: {
            id: 13,
            photoUrl: "https://imageurl.com/photo/3.jpg",
            title: "EARTH",
            caption: "WONDERFUL!",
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
    modal: {
        modalType: "POST_PHOTO"
    }
  },
  errors: {
    session: ["Invalid username/password"],
    comment: ["Body cannot be blank"]
  },
  session: { currentUserId: 1 }
}
```
```
{
    entities: {
        users: {
            5: {
                id: 5
                username: AlphaTest
            },
            6: {
                id: 6
                username: BetaTest
            }

        }

        questions:{
          2: {
                id: 4
                authorId: 5
                title: Test Post Title
                body: Test post body.
                numLikes: 4
            }
        }

        answers: {
            7: {
                id: 5
                authorId: 8
                questionId: 2
                title: Test Post Title
                body: Test post body.
                numLikes: 4
            }
        }

        comments: {
            4: {
                id: 4,
                commenterId: 6
                body: Test Comment
                numLikes: 3
            }

        }

        likes: {
            1: {
                id: 1,
                likerId: 5,
                postId: 2 ,
                commentId: null
            }
             2: {
                id: 2,
                likerId: 6,
                postId: null,
                commentId: 4
            }
        }

        ui: {
            modal: true/false
        }

        errors: {
            login: ["Your username or password is incorrect"],
            signupForm: ["You must pick a valid username, email, and password"],
            postForm: ["Title and body cannot be blank"],
            commentForm: ["Body cannot be blank"],
        }

    }

}
```
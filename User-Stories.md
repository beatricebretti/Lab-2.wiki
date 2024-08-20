This are the User Stories for the development of the _Writter_ app: 

# User Authentication
### 1. User SignIn
- As a new user, I want to sign up for an account by providing my `email`, `username`, and `password`, so that I can create a profile and start using the platform.
- **Acceptance Criteria:** 
> - The user can enter a valid `email`, `username`, and `password` during registration.
> - An error message is shown if any field is missing or invalid.
> - The user receives a confirmation message that the account was created and it's directed to the app's `Home` page.
### 2. User LogIn
- As a registered user, I want to sign in using my `email` and `password`, so that I can access my account and interact with the platform.
- **Acceptance Criteria:** 
> - The user can login with their registered `email`/`username` and `password`.
> - An error message is shown if the credentials are incorrect.
> - The user remains loggedin until they signout or the session expires.

# Profile Management
### 3. Editing Profile Info 
- As a user, I want to have a profile page where I can configure my information (`username`, `bio`, `password`, `email`), so that I can personalize my profile and details on the app.
- **Acceptance Criteria:** 
> - The user needs to be loggedin
> - The user can input and update their `username`, `bio`, `password` and `email`.
> - The profile updates are saved and displayed on their profile page (`username` and `bio`).

# Post Creation and Editing
### 4. Creating Post
- As a user, I want to create posts with a minimum length of one word, so that I can share my thoughts in the blog.
- **Acceptance Criteria:** 
> - The user needs to be loggedin
> - The user can write a post with a minimum length of one word.
> - The post can be submitted and displayed on their profile or feed.
> - If the post is empty the user receives an error message.
### 5. Adding Media to Posts
- As a user, I want to include links, images, and videos in my posts, so that I can make my blog posts as I want.
- **Acceptance Criteria:** 
> - The user needs to be loggedin
> - The user can attach images, links, or videos to a post.
> - The media is displayed correctly.
> - The post can be published with or without media.
> - If the media format is incorrect an error message should be displayed. 
### 6. Editing and Deleting Posts
- As a user, I want to edit or delete my posts, so that I can correct or remove content when necessary.
- **Acceptance Criteria:** 
> - The user needs to be loggedin and must have at least one post created.
> - The user can edit the content of their own posts.
> - The user can delete their own posts.
> - Changes are saved and reflected immediately.

# Interaction
### 7. Viewing Posts
- As a user, I want to view posts from other users, so that I can stay updated with what others are sharing.
- **Acceptance Criteria:** 
> - The user can see a feed of posts.
> - Posts display the content, media (if any) and the author’s username.
### 8. Liking Posts
- As a user, I want to like posts from other users, so that I can engage with some posts.
- **Acceptance Criteria:** 
> - The user needs to be loggedin
> - The user can click a `like` button on posts.
> - The like count increases or decreases.
> - The user cannot like a post more than once.
### 9. Commenting on Posts
- As a user, I want to comment on posts from other users, so that I can share my thoughts.
- **Acceptance Criteria:** 
> - The user needs to be loggedin
> - The user can leave a comment under a post.
> - Comments are displayed in an order.
> - The user can delete their own comments after posting them.
### 10. Tagging Users in Comments
- As a user, I want to tag other users in comments, so that I can direct thoughts to them.
- **Acceptance Criteria:** 
> - The user needs to be loggedin
> - The user can tag other users using the `@` symbol followed by the `username`.
> - Tags are clickable and lead to the tagged user’s profile.
### 11. Following/Unfollowing other Users
- As a user, I want to follow other users, so that I can engage with my friends/people I'm interested in.
- **Acceptance Criteria:** 
> - The user needs to be loggedin
> - The user can follow other user using a `follow` button.
> - The amount of people followed/followers should be updated in the user's profile.
> - The user can unfollow the user using the same button, but over hovering it must say `unfollow`.


# Searching
### 12. Searching Posts by Hashtags
- As a user, I want to search posts using hashtags, so that I can find content related to specific topics of interest.
- **Acceptance Criteria:** 
> - The user can search posts by entering a hashtag in a search bar.
> - Results display all posts containing the searched hashtag.
> - Clicking on a hashtag in a post redirects to posts using that hashtag.
### 13. Searching Posts by Trending
- As a user, I want to see the most used hashtags of the day, so that I can discover trending topics.
- **Acceptance Criteria:** 
> - The user can view a list of the top trending hashtags of the day/week/etc (like a filter option).
> - Clicking on a hashtag in a post redirects to posts using that hashtag.
> - The trending list updates based on the comments and hashtags of that period of time.
### 14. Searching Users
- As a user, I want to be able to search other suers, so that I can discover people/friends.
- **Acceptance Criteria:** 
> - The user needs to be loggedin
> - The user can view a list of persons that match the searching. 
> - The user can click on a user and go to their profile to follow/just see their posts, etc.
> - If the username searched doesn't exist it should show an error message (user not found).  
 

## REQUIREMENTS
### Authentication & User Types
1. The system shall provide user registration based on
   1.1. Valid email address
   1.2. Strong password with at least 12 characters including at least 1 special character (*.-!@?).
2. The users shall access the system via valid email address and valid password.
3. When a user forgets their password, the system shall provide password recovery.
   3.1. The system shall send a recovery email to the registered email address of the user. 


### Community and Template Creation
4. The system shall include mechanisms for creating communities with
   4.1. Unique name
   4.2. Privacy policy
      4.2.1. Where a community creator creates a private community, a new user shall be able to join the community if 
         4.2.1.1. Community creators invite them.
         4.2.1.2. Users shall be able to create join request and community creators  or acceptance of join request
5. Community creators shall have the ability to define post templates with 
   5.1. The field names of the interested content
   5.2. The data type of the fields
      5.2.1. The system shall provide options from W3C data types
   5.3. The status of the fields whether required or optional.
6. Users shall be able to create posts from either default template or customized templates that the community creator created before.
   6.1. Default template shall include 
      6.1.1. Required field “Title” with text format having at most 50 characters,
      6.1.2. Optional field “Description” with text format having at most 300 characters,
      6.1.3. Optional field “Photo” with JPEG, JPG or PNG format,
      6.1.4. Optional field “Location” with geolocation format
### Community Management
7. If a community creator decides to delete a community, then the system shall archive the community's data to prevent loss of user-generated content.
8. The system shall prevent community creators from leaving without transferring ownership, ensuring continuity and stability within communities.
9. The system shall include a reporting system for users to flag unwanted content.
10. If offensive content is detected within a community, moderators shall have the capability to remove such content.
### Search 
11. The users shall be able to make basic search by filtering
   11.1. Users by their names
   11.2. Communities by their names
12. The users shall be able to search posts by filtering
   12.1. The author
   12.2. Specific keywords
   12.3. Dates


### User Actions
13. The system shall facilitate communication between users through
   13.1. Publishing posts
   13.2. Liking or disliking an existing post
   13.3. Making comments to a post
   13.4. Replying comments under the post
14. Users shall edit and remove their posts and comments.
15. When a user edits or removes their activity such as their post or their comment, the system shall mark the activity as edited.
16. Users shall have the ability to create customizable profiles with 
   16.1. Nickname, 
   16.2. About me,
   16.3. Profile picture,
   16.4. Birthday,
   16.5. Living location
17. Users shall be able to follow communities and other users.
18. When a user follows a community, they can see the activities such as posts and comments inside the community however, they cannot create posts.
***



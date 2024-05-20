
### User Manual for Django Project UI

---

#### Table of Contents
1. [Introduction](#introduction)
2. [Login and Registration](#login-and-registration)
3. [Home Page](#home-page)
4. [Community Management](#community-management)
5. [Post Management](#post-management)
6. [User Profile](#user-profile)
7. [Advanced Features](#advanced-features)
8. [Navigation Summary](#navigation-summary)

---

### Introduction

This user manual provides a guide to navigating through the Django project's user interface. It covers essential UI elements, user actions, and the overall flow of the application.

### Login and Registration

#### Login
- **URL:** `/login_user`
- **Description:** Users can log in using their credentials.
- **Fields:**
  - Username
  - Password
- **Buttons:**
  - Login

#### Registration
- **URL:** `/register`
- **Description:** New users can register for an account.
- **Fields:**
  - Username
  - Email
  - Password
  - Confirm Password
- **Buttons:**
  - Register

### Home Page

#### Home
- **URL:** `/home`
- **Description:** The home page displays a summary of user activities and community posts.
- **Sections:**
  - Recent Posts
  - Community Highlights

### Community Management

#### Create Community
- **URL:** `/create_community`
- **Description:** Users can create new communities.
- **Fields:**
  - Community Name
  - Description
- **Buttons:**
  - Create

#### Community Home
- **URL:** `/community_home`
- **Description:** Displays the community's main page with posts and member activities.
- **Sections:**
  - Community Posts
  - Member List

#### Search Communities
- **URL:** `/search_communities`
- **Description:** Users can search for existing communities.
- **Fields:**
  - Search Term
- **Buttons:**
  - Search

### Post Management

#### Create Post
- **URL:** `/create_post`
- **Description:** Users can create new posts within a community.
- **Fields:**
  - Post Title
  - Content
- **Buttons:**
  - Post

#### Display Post
- **URL:** `/display_post`
- **Description:** Displays the details of a specific post.
- **Sections:**
  - Post Content
  - Comments

#### Search Posts
- **URL:** `/search_posts`
- **Description:** Users can search for posts within a community.
- **Fields:**
  - Search Term
- **Buttons:**
  - Search

#### Advanced Search Posts
- **URL:** `/advanced_search_post`
- **Description:** Users can perform advanced searches for posts using various filters.
- **Fields:**
  - Various search criteria based on post attributes
- **Buttons:**
  - Search

### User Profile

#### Edit Profile
- **URL:** `/edit_profile`
- **Description:** Users can edit their profile information.
- **Fields:**
  - Profile Picture
  - Bio
  - Contact Information
- **Buttons:**
  - Save Changes

#### View Profile
- **URL:** `/user_profile`
- **Description:** Displays the user's profile information.
- **Sections:**
  - Personal Information
  - User's Posts
  - User's Communities

### Advanced Features

#### Create Template
- **URL:** `/create_template`
- **Description:** Users can create custom templates for community posts.
- **Fields:**
  - Template Name
  - Template Structure
- **Buttons:**
  - Save Template

#### Get Template Dict
- **URL:** `/get_template_dict`
- **Description:** Retrieves template details for creating posts.

#### Display Join Invitations
- **URL:** `/display_join_invitations`
- **Description:** Displays pending community join invitations.
- **Buttons:**
  - Accept
  - Decline

### Navigation Summary

1. **Login or Register:** Start by logging in or registering a new account.
2. **Home Page:** After logging in, navigate to the home page to see recent activities.
3. **Community Management:** Create or join communities from the community management sections.
4. **Post Management:** Create, search, and view posts within communities.
5. **User Profile:** Edit and view your profile information.
6. **Advanced Features:** Use advanced search and template creation features as needed.

---

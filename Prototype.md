Documentation prototype

_TODO_:
- [ ] create sidebar structure
- [ ] update wiki with details

# Description
This application allows you to unite people with a common interest - reading books. The functionality allows users to share their opinions by writing book reviews, allows you to create rooms for joint discussion of books with the possibility of creating a video chat. In addition, the functionality of the application allows you to make personal notes about the book you read

# Generic System View
The user initially gets to the main page, from which it is possible to go to the following pages:
- sign in page
- reviews page (search page)
- list of rooms for discussing books

The system implies limited functionality for unauthorized users (read only). 

Authorized users are able to:
- leave reviews
- create book discussion rooms
- join existing rooms
- have access to a personal notes page for each book
- add books to favorites

# Functional Requirements
## 1. Types of users
### 1.1 Unauthorized users
**Description**: a user who has not passed registration and/or authorization
**Available functionality:**
- viewing the main page
- registration
- authorization
- viewing the reviews page (search pages)
- viewing the rooms page (list of rooms)
### 1.2 Authorized users
#### **Description**: a user who has been registered and authorized
#### **Available functionality:**
- functionality available to unauthorized users
- visit personal profile page
- edit personal info
- visit personal notes page (summary)
- view a specific room (accessible to the user)
- the ability to be added as a member of the room (accessible to the user)
- the ability to create/edit/delete a room
- add a review of a book on the reviews page (search page)
- rate the book (0-5 stars)
- add the book to favorites
- the ability to rate another user's review (+ or -)
- log out

## 2. User application
### 2.1 Home page
(Root URL)
#### 2.1.1 Header
Requirements:

- header is sticky
  
Nested components:
1) Unauthorized User:
- Logo + app name
- Reviews (Search)
- Rooms
- Sign up / Sign in
2) Authorized User:
- Logo + app name
- Reviews (Search)
- Rooms
- Summaries
- Profile page (dropdown with Profile, Settings, Sign out)

#### 2.1.2 Main
- project name
- description
- anchor link to About us (with the arrow) - scrolls to the About us section by clicking

#### 2.1.3 About us
- Blocks describing the main functionality of the application
  1) Join
      - section name
      - icon
      - description 
      - button
        - **authorized user** - link to the profile page
        - **unauthorized user** - link to the registration/authorization page
  2) Communicate
      - section name
      - icon
      - description
      - button
        - **all types of users** - link to the reviews (search) page
  3) Have fun
      - section name
      - icon
      - description
      - button
        - **all types of users** - link to the Rooms page
#### 2.1.4 Our Heroes
- blocks with information about the developers of the app
  - photo
  - first & last name
  - description

#### 2.1.5 Footer
- the year of app creation
- copyright
- logo
- _link to the github repository_ - ?

### 2.2 Registration and Authorization page
#### 2.2.1 Header
- link to header requirements
#### 2.2.2 Logo _(or just the name of app)_
#### 2.2.3 Page name
#### 2.2.4 Registration form
- nickname input
- email input
- password input
- password confirmation
- confirmation button
#### 2.2.5 Link to the authorization page
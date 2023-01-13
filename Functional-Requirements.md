# 1. Types of users
## 1.1 Unauthorized users
**Description**: a user who has not passed registration and/or authorization
**Available functionality:**
- viewing the main page
- registration
- authorization
- viewing the reviews page (search pages)
- viewing the rooms page (list of rooms)
## 1.2 Authorized users
### **Description**: a user who has been registered and authorized
### **Available functionality:**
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

# 2. User application
## 2.1 Home page
(Root URL)
### 2.1.1 Header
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

### 2.1.2 Main
- project name
- description
- anchor link to About us (with the arrow) - scrolls to the About us section by clicking

### 2.1.3 About us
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
### 2.1.4 Our Heroes
- blocks with information about the developers of the app
  - photo
  - first & last name
  - description

#### 2.1.5 Footer
- the year of app creation
- copyright
- logo
- _link to the github repository_ - ?

## 2.2 Registration and Authorization page
### 2.2.1 Header
- link to header requirements
### 2.2.2 Logo _(or just the name of app)_
### 2.2.3 Page name
### 2.2.4 Registration form
   - nickname input
   - email input
   - password input
   - password confirmation
   - confirmation button
### 2.2.5 Link to the authorization page

## 2.3 Search Books Page
### 2.3.1 [[Header|#211-header]]
### 2.3.2 Search Books Top Section
Nested components:
1) Select sorting Books by:
   - date (oldest | newest)
   - alphabet
      - name (A-Z | Z-A)
      - author (A-Z | Z-A)
   - rating (asc | desc)
   -_ (number of created rooms) _-?
2) Search Books Input:
   - should perform search both by authors and book names
   - search icon
   - input
   - search button (disabled if input empty?)
      - on click - re-requests search with input value
   - _perform a debounce (delay for search request) or throttling (perform a search by every key press and show results)_ - ?

### 2.3.3 Sidebar. Filter books by genres
Components:
   - in top select genre buttons. If users select categoryes, they can see or delete choosen filter
   - clear all filters
   - list genres

### 2.3.3 List of Books
Block Book. If user click on this block, then open Book Page
Components:
   - photo book
   - name of book
   - author of book
   - description book
   - rating of book (5 star of smth else)
   - button "Add to favorites".
      * Authorization User. Add this book to favorites.
      * Unauthorized User. Open sign up Page.
   - button "View" (or smth else). Open Book Page
   - button "Add to Notes". 
      * Authorization User. Add this book to My Notes.
      * Unauthorized User. Open sign up Page.
   - count rooms of this book.
   - select list of rooms. (avatar room and name) - ?
      * Authorization User. Open this room Page.
      * Unauthorized User. Open sign up Page.

## 2.4 Book Page
### 2.4.1 Book info:
   - photo book
   - name of book
   - author of book
   - description book
   - button "Add to favorites".
      * Authorization User. Add this book to favorites.
      * Unauthorized User. Open sign up Page.
   - button "Add to Notes". 
      * Authorization User. Add this book to My Notes.
      * Unauthorized User. Open sign up Page.
### 2.4.2 Book Rooms Info:
   1) Header name block
   2) List rooms:
      - avatar room
      - name of room
      - sammary of room
      - button "Learn more" (or smth else)
         * Authorization User. Open this room Page.
         * Unauthorized User. Open sign up Page.
### 2.4.3 Reviews:
Components:
   1) Rating 5 stars (or enything else). User can rate the book [0-5]
         * Authorization User. Add user rating.
         * Unauthorized User. Open sign up Page.
   2) Write reviews button.
         * Authorization User. Open Reviews Modal.
            - avatar book
            - name of book
            - author of book
            - textarea to comment
            - is this reviews have a spoiler (true/false)
            - button "Add"
         * Unauthorized User. Open sign up Page.
   3) Community Reviews. User can see only few comments, maybe 5 or more?
      - avatar user
      - nickname user
      - date of review
      - count of community's like and dislike. User can click "like" or"dislike"
         * Authorization User. Add like or dislike.
         * Unauthorized User. Open sign up Page.
      - comment. If this comment is marked as a spoiler user can read it if clicks on "Read spoiler" button
      - button "Read more reviews". Adds more community's review to this list.
   4) More book of this author?
      - avatar of book
      - name of book

## 2.5 All rooms page
### 2.5.1 Header
- link to header requirements
### 2.5.2 Page name
### 2.5.3 Search bar
The search bar allows you to search by book (author, title) and consists of 2 elements:
- text field
- the "Search" action button 
### 2.5.4 Sorting block
The sorting block orders the output according to a given criterion and consists of 2 sorting options
- Date of the meeting 
- Number of participants
### 2.5.4 Filtration unit
The filtering block orders the output according to the specified criterion:
- my rooms
### 2.5.5 Room creation button
- **Authorization User** - opening the room creation form
- **Unauthorized User** - link to the registration/authorization page.

### 2.5.6 List of rooms
Each room is a block with information:
- unique name of the room
- book cover book
- title book
- author
- number of participants
- meeting date
## 2.4 Room page
### 2.4.1 Header
- link to header requirements
### 2.4.2 Block with room information
Central unit with information about the room:
- unique name of the room
- book cover
- title of the book
- author of the book
- number of participants
- date of the meeting
### 2.4.3 Block with meeting information
Block with information about the meeting:
- date of the meeting
- name of the day of the week
- time of the meeting
- link to the zoom
### 2.4.4 List of participants
- participant's avatar 
- participant's nickname
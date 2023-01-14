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
### 2.3.1 [Header](#211-header)
### 2.3.2 Search Books Search Bar Section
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
3) Select Number of search results per page
  - block with buttons with available search results per page: 10/20/30/show all
    - 10 results by default
    - if results is less or equal 10 - don't show this block

### 2.3.3 Search Results Section
- List of books components
- Book Component 
   - on click open Book Page (link)
   - contains:
     - cover of book
     - name of book
     - author of book
     - description of book
     - rating of book
       - value from 0 to 5
       - show average rating from all user's ratings of this book
     - button "Add to favorites".
        * Authorized User. 
          - Add this book to favorites.
        * Unauthorized User. 
          - Open sign up Page.
     - button "View". 
        - Open Book Page
     - button "Add Note". 
        * Authorized User. 
          - redirect to My Notes page for this book
        * Unauthorized User. 
          - Open sign up Page.
     - count of available rooms of this book.
       - if there is no available rooms for this book - show block with link to creating room for this book
          * Authorized User. 
            - redirect to rooms page for this book
          * Unauthorized User. 
            - Open sign up Page.
     - select list of rooms. (avatar room and name) - ?
        * Authorized User. 
          - Open this room Page.
        * Unauthorized User. 
          - Open sign up Page.

## 2.4 Book Page
### 2.4.1 Book info:
   - cover of book
   - name of book
   - author of book
   - description of book
   - button "Add to favorites".
      * Authorized User. 
        - Add this book to favorites.
      * Unauthorized User. 
        - Open sign up Page.
   - button "Add to Notes". 
      * Authorized User. 
        - redirect to My Notes page for this book.
      * Unauthorized User. 
        - Open sign up Page.
### 2.4.2 Book Rooms Info:
   1) Title
   2) List of rooms:
      - _avatar of room_ - ?
      - name of room
      - summary of room
      - button "Learn more"
        * Authorized User. 
          - redirect to selected room page.
        * Unauthorized User. 
          - Open sign up Page.
### 2.4.3 More books of this Author button
  - on click - redirect to the search with author applied to input
### 2.4.4 Reviews:
Components:
   1) Average Rating
   2) Write review button.
       * Authorized User. 
         - Add review button.
           - on click - show review form
             - rating - from 0 to 5
             - textarea with review
             - is this reviews have a spoiler (true/false)
             - submit button (send POST request to BE)
               - on submit succeed - success alert
               - on any request failure - error alert
             - cancel button (hide review form)
       * Unauthorized User. 
         - Open sign up Page.
   3) Reviews.
      - User can see only 10 reviews
      - load more reviews on scroll to bottom
      - Review Component:
        - user's avatar
        - nickname
        - date of review sent
        - like/dislike icons, count of community's like and dislike. 
         * Authorization User. 
           - click like or dislike.
             - on click 
               - color of icon changes
               - if clicks the opposite icon
                 - color of previously selected icon sets to default 
                 - count of previously selected likes/dislikes decrements
                 - count of selected likes/dislikes increments
                 - color of selected icon changes
               - count of likes/dislikes increments
               - if clicks the same icon once again
                 - color sets to default 
                 - count of likes/dislikes decrements
         * Unauthorized User. 
           - Open sign up Page.
      - review's description
        - if description lines count is more than 10 - show 'read more' button and hide all content below
        - if marked as a spoiler 
          - user sees "Read spoiler" button
          - content is hidden
          - on click - show content
      - if user left review on this book before
        - display their review on the top
        - highlight review with background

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
## 2.6 Room page
### 2.6.1 Header
- link to header requirements
### 2.6.2 Block with room information
Central unit with information about the room:
- unique name of the room
- book cover
- title of the book
- author of the book
- number of participants
- date of the meeting
### 2.6.3 Block with meeting information
Block with information about the meeting:
- date of the meeting
- name of the day of the week
- time of the meeting
- link to the zoom
### 2.6.4 List of participants
- participant's avatar 
- participant's nickname
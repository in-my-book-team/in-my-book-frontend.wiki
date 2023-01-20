# 1. Types of users
## 1.1 Unauthorized users
**Description**: a user who has not passed registration and/or authorization
**Available functionality:**
- viewing the main page
- registration
- authorization
- viewing the [search books page](#23-search-books-page)
- viewing the [rooms page](#25-all-rooms-page)
## 1.2 Authorized users
### **Description**: a user who has been registered and authorized
### **Available functionality:**
- functionality available to unauthorized users
- visit personal profile page
- edit personal info
- visit personal notes page (summary)
- view a specific room (accessible to the user)
- the ability to be added as a member of the room
- the ability to create/edit/delete a room
- add a review of a book on the [book page](#24-book-page)
- rate the book (0-5 stars)
- add the book to favorites
- the ability to like or dislike another user's review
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
- Home
- Books
- Rooms
- Sign up / Sign in
2) Authorized User:
- Logo + app name
- Home
- Books
- Rooms
- Notes
- Favorites icon (on click - redirect to Favorite Books page)
- Profile Dropdown with Username
  - Profile
  - Sign out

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
        - **all types of users** - link to the Search Books page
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

## 2.2 Sign up page
### 2.2.1 [Header](#211-header)
### 2.2.2 Page name
### 2.2.3 Sign up form
   - nickname input
     - should be unique. <br/> if account with this nickname already exists - show an error text below input and set border color of input to red
   - email input
     - should be unique. <br/> if account with this email already exists - show an error text below input and set border color of input to red
   - password input
     - icon 'watch' 
       - on click - show input value
     - the field must be hidden (replaced by symbol '*') for privacy 
     - Minimum eight characters, at least one letter, one number and one special character <br/> if password doesn't meet requirements - show an error text below input and set border color of input to red
   - password confirmation input
     - icon 'watch' 
       - on click - show input value
     - the field must be hidden (replaced by symbol '*') for privacy 
     - the password must match the value entered by the user in **password input** <br/> if password doesn't match the previous one - show an error text below input and set border color of input to red
   - submit button
     - on click 
       - send confirmation letter to user's email to confirm registration
       - hide registration form
       - show a text "please confirm your email, we've sent you a letter", with a **link to mail provider**
       <br/> e.g. if user had been registered with `@gmail.com` domain, show the `https://mail.google.com/` link below
       - when user confirm their registration - redirect to the Profile Page
### 2.2.5 Link to the Sign In page
- on click - redirect to Sign In page

## 2.3 Sign In page
### 2.3.1 [Header](#211-header)
### 2.3.2 Page name
### 2.3.3 Sign in form
   - email input
   - password input
      - icon 'watch' 
        - on click - show input value
      - the field must be hidden (replaced by symbol '*') for privacy 
   - submit button
     - on click 
       - send login request to the server
         - if there is account with this email and password is correct
           - redirect to Profile Page
         - if there is no account with the entered email address
           - show an error text below input and set border color of input to red
         - if password is incorrect
           - show an error text below input and set border color of input to red

### 2.3.5 Link to the Sign Up page
- on click - redirect to Sign Up page

## 2.4 Search Books Page
### 2.4.1 [Header](#211-header)
### 2.4.2 Search Books Search Bar Component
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
   - search button
      - disabled if input empty
      - on click - re-requests search with input value
   - _perform a debounce (delay for search request) or throttling (perform a search by every key press and show results)_ - ?
3) Select Number of search results per page
  - block with buttons with available search results per page: 10/20/30/show all
    - 10 results by default
    - if results total count is less or equal 10 - don't show this block

### 2.4.3 Search Results Section
- List of books components 
- Book Component 
   - on click open [Book Page](#24-book-page)
   - contains:
     - cover of book
     - name of book
     - author of book
     - description of book
     - rating of book
       - value from 0 to 5
       - show average rating from all user's ratings of this book
     - button "Add to favorites"/"Remove from favorites"
        * Authorized User.             
          - on click
            - Add/Remove this book from favorites.
            - set button to "Remove from favorites"/"Add to favorites"
        * Unauthorized User. 
          - Open sign up Page.
     - button "View". 
        - Open Book Page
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

### 2.4.4 Pagination of Search Result
* Redraw [Search Results Section](#243-search-results-section) with new page Results
- Should be drawn if count of Books more then "Select Number of search results per page"
- Nested components:
   - button "<<" always open First Page
   - button "<" open Previous Page
   - links of number pages.
      * hover effect
      * the current page number should be different from other page numbers
   - button ">" open Next Page
   - button ">>" always open Last Page
   - if open First page, buttons "<<" and "<" - disabled.
   - if open Last page, buttons ">>" and ">" - disabled.

## 2.5 Book Page
### 2.5.1 [Header](#211-header)
### 2.5.2 Book info:
   - cover of book
   - name of book
   - author of book
   - description of book
   - button "Add to favorites"/"Remove from favorites".
      * Authorized User
       - on click
          - Add/Remove this book from favorites.
          - set button to "Remove from favorites"/"Add to favorites"
      * Unauthorized User. 
        - Open sign up Page.
   - button "Add Note". 
        * Authorized User.
          - on click - show Add Note form (modal window)
            - textarea with Note
            - submit button (send POST request to BE)
              - on submit succeed 
                - success alert
                - redirect to My Notes page for this book
              - on any request failure - error alert
            - cancel button (close modal window)
        * Unauthorized User. 
          - Open sign up Page.
### 2.5.3 Book Rooms Info:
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
### 2.5.4 More books of this Author button
  - on click - redirect to the search with author applied to input
### 2.5.5 Reviews:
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

## 2.6 All rooms page
### 2.6.1 [Header](#211-header)
### 2.6.2 Page name
### 2.6.3 Search Rooms Search Bar Section
Nested components:
1) Select sorting Rooms by:
  - Date of the meeting 
  - Number of participants
2) Search Books Input:
   - should perform search both by authors and book names
   - should perform search by room name
   - search icon
   - input
   - search button 
      - disabled if input empty
      - on click - re-requests search with input value
   - _perform a debounce (delay for search request) or throttling (perform a search by every key press and show results)_ - ?
3) Select Number of search results per page
  - block with buttons with available search results per page: 10/20/30/show all
    - 10 results by default
    - if results total count is less or equal 10 - don't show this block
4) Filtration unit
The filtering block orders the output according to the specified criterion:
  - my rooms
### 2.6.4 Room creation button
- **Authorized User** 
  - on click - open the room creation form
    <br/> **Fields:**
    - unique name of the room input
    - title of the book (book with proper ISBN loaded) input
      - on change
        - perform search with books title and author
        - _perform a debounce (delay for search request) or throttling (perform a search by every key press and show results)_ - ?
    - add participants button
      - on click - show user search input (by unique nickname)
        - _perform a debounce (delay for search request) or throttling (perform a search by every key press and show results)_ - ?
        - if no users found - show "No users with this nickname were found"
        - if user is found - show checkbox
          - on click - set checkbox to "checked" state
        - apply button
           - on click - hide search input and apply selected users to list of participants
        - cancel button 
           - on click - hide search input without applying selected users to list of participants
    - date of the meeting (input with type=date)
    - private room switch
    - disclaimer (if you set your room to private - users have to send join requests, and they aren't able to join your room themselves)
    - submit button (send POST request to BE)
      - on submit succeed - success alert
      - on any request failure - error alert
- **Unauthorized User** 
  - link to the registration/authorization page.

### 2.6.5 List of rooms
Each room is a component with the following information:
- unique name of the room
- book cover
- book name
- author name
- number of participants
- meeting date
- if room is private
  - show "Request Join" button
    - on click 
      - **Authorized User** 
        - send join request to the room owner
        - show success alert
        - button is changed to "Cancel Request"
          - on click 
            - delete sent request
            - show success alert
            - button is changed to "Request Join"
      - **Unauthorized User** 
        - link to the registration/authorization page.

### 2.6.6 Pagination of List of rooms
* Redraw [List of rooms](#265-list-of-rooms) with new page Results
- Should be drawn if count of Books more then "Select Number of search results per page" (link)
- Nested components:
   - button "<<" always open First Page
   - button "<" open Previous Page
   - links of number pages.
      * hover effect
      * the current page number should be different from other page numbers
   - button ">" open Next Page
   - button ">>" always open Last Page
   - if open First page, buttons "<<" and "<" - disabled.
   - if open Last page, buttons ">>" and ">" - disabled.

## 2.7 Room page
### 2.7.1 [Header](#211-header)
### 2.7.2 Block with room information
- unique name of the room
  - Owner of room has edit button
    - on click - open edit form of name of the room
- book cover
- title of the book
- author of the book
### 2.7.3 Block with meeting information
Block with information about the meeting:
- date of the meeting
  - Owner of room has edit button
    - on click - open edit form of name of the room
- name of the day of the week
- time of the meeting (according user's timezone)
  - Owner of room has edit button
    - on click - open edit form of time of the meeting
- link to the zoom
  - Owner of room has edit button
    - on click - open edit form of link to the zoom
### 2.7.4 List of participants
- total number of participants
- Membership requests block only for owner of room
  - List af user wanted to join club
    - user's avatar
    - user's nickname
    - Add button
      - on click - add user to member
    - Remove user button
      - on click - remove user from Membership requests list
- Add new members block only for owner of room
  - search bar component:
    - input
      - Search members by name
    - search button
    - user search results list component:
      - user's avatar
      - user's nickname
      - Add button
        - on click - add user to member
          - if user already add to room 'Add button' is not active
- participants component
  - participant's avatar 
  - participant's nickname
  - for owner of room:
    - Remove user button
      - on click - remove user from Membership list

## 2.8 Favorite books page
- Available only for **Authorized users**
- The page is private
### 2.8.1 [Header](#211-header)
### 2.8.2 List of books
Book list which user added to favorites
### 2.8.3 Search Results Section
- List of books components:
<br/> Book Component 
   - on click open [Book Page](#24-book-page)
   - contains:
     - cover of book
     - name of book
     - author of book
     - description of book
     - rating of book
       - value from 0 to 5
       - show average rating from all user's ratings of this book
     - button "Remove from favorites".
       - on click
          - Remove this book from favorites.
          - set button to "Add to favorites"
     - button "View". 
        - Open Book Page
     - button "Add Note". 
          - redirect to My Notes page for this book
     - count of available rooms of this book.
       - if there is no available rooms for this book - show block with link to creating room for this book
            - redirect to rooms page for this book
     - select list of rooms. (avatar room and name) - ?
          - Open this room Page.

## 2.9 User Notes Page
Requirements:
- Only available to authorized users
- The page is private (Notes are not visible to other users)
### 2.9.1 [Header](#211-header)
### 2.9.2 Page name
### 2.9.3 Books Search Bar Component
- Perform a search among books that already have a note
### 2.9.4 List of books with notes
- 10 Books with Notes are displayed per page by default
- load more Books with Notes on scroll to bottom
- List of books components:
<br/> Book Component 
   - on click open [Note Page](#210-note-page)
   - contains:
     - cover of book
     - name of book
     - author of book
     - description of book
     - rating of book
       - value from 0 to 5
       - show average rating from all user's ratings of this book
     - button "Add to favorites"/"Remove from favorites".
       - on click
          - Add/Remove this book from favorites.
          - set button to "Remove from favorites"/"Add to favorites"
     - total notes count
     - button "View". 
        - Open [Note Page](#210-note-page)
## 2.10 Note Page
- shows notes for book that user opened
### 2.10.1 Book Info
Contains:
  - cover of book
  - name of book
  - author of book
  - description of book
  - rating of book
    - value from 0 to 5
    - show average rating from all user's ratings of this book
  - button "Add to favorites"/"Remove from favorites".
    - on click
      - Add/Remove this book from favorites.
      - set button to "Remove from favorites"/"Add to favorites"
### 2.10.2 Add New Note button
- on click - show Add Note form (modal window)
  - note title
  - textarea with Note
  - submit button (send POST request to BE)
    <br/> On click:
    - validate note title and description fields
      - if at least one field is empty
        - set empty field border color to red
        - show message below the input
        - if user entered some value to input 
          - set border color to default
          - remove message
    - on submit succeed 
      - success alert
      - close modal window
      - new note is displayed at the bottom of notes list with **creation date**
    - on any request failure - error alert
    - cancel button (close modal window)
### 2.10.3 Notes list
Displays the list of note components sorted by creation date (from new to old)
Note component:
  - Note's title
  - creation date
  - Note's description
  - Edit button
    - on click 
      - open modal window with note form with filled in data
        - note title
        - textarea with Note
        - submit button (send POST request to BE)
        <br/> On click:
           - validate note title and description fields
             - if at least one field is empty
               - set empty field border color to red
               - show message below the input
               - if user entered some value to input 
                 - set border color to default
                 - remove message
           - on submit succeed 
             - success alert
             - close modal window
             - update note's title and/or description
           - on any request failure - error alert
        - cancel button (close modal window)
  - Delete Note button
    - on click
      - show confirm message (modal window)
        - on cancel - close modal window
        - on delete - remove note from the list

## 2.11 My Profile Page 
- Available only for Authorized users
### 2.11.1 [Header](#211-header)
### 2.11.2 Page name
### 2.11.3 Profile info
- user's email input
  - is always disabled (user cannot change email)
- user's nickname input
  - on change 
    - check if nickname is unique
      - if account with this nickname already exists - show an error text below input and set border color of input to red
- old password input
  - icon 'watch' 
    - on click - show input value
  - the field must be hidden (replaced by symbol '*') for privacy 
  - if password doesn't match current user password - show an error text below input and set border color of input to red
- new password input
  - icon 'watch' 
    - on click - show input value
  - the field must be hidden (replaced by symbol '*') for privacy 
  - Minimum eight characters, at least one letter, one number and one special character
  - shouldn't be equal to the old password
  - if password doesn't meet requirements - show an error text below input and set border color of input to red
- password confirmation input
  - icon 'watch' 
    - on click - show input value
  - the field must be hidden (replaced by symbol '*') for privacy 
  - the password must match the value entered by the user in password input
  - if password doesn't match the value entered in password input - show an error text below input and set border color of input to red
- save button
  - disabled by default
  - on any user info input change 
    - enable button
    - on click
      - on save succeed 
        - success alert
        - close modal window
      - on any request failure - error alert
      - send the user an email notifying that the data has changed
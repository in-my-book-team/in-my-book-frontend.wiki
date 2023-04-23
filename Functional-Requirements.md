# 1. Types of users

## 1.1 Unauthorized users

**Description**: a user who has not passed registration and/or authorization
**Available functionality:**

- viewing the main page
- registration
- authorization
- visit the [search books page](#27-search-books-page)
- visit the [rooms page](#29-search-rooms-page)

## 1.2 Authorized users

### **Description**: a user who has been registered and authorized

### **Available functionality:**

- viewing the main page
- visit the [search books page](#27-search-books-page)
- visit the [rooms page](#29-search-rooms-page)
- visit personal profile page
- edit personal info
- visit personal notes page (summary)
- visit favorites books page
- view a specific room (accessible to the user)
- the ability to be added as a member of the room
- the ability to create/edit/delete a room
- the ability to create/edit/delete a note
- add a review of a book on the [book page](#28-book-page)
- rate the book (0-5 stars)
- add the book to favorites
- like or dislike another user's review
- log out

# 2. User application

## 2.1 Common components

### 2.1.1 Header

Requirements:

- header is sticky

Nested components:

1. All type of users:

- Logo + app name
  - on click
    - redirect to the [Home page](#22-home-page)
- [Home](#22-home-page)
- [Books](#27-search-books-page)
- [Rooms](#29-search-rooms-page)

2. Unauthorized User:

- [Sign up](#23-sign-up-page)
- [Sign in](#26-sign-in-page)

3. Authorized User:

- [Notes](#212-notes-page)
- Favorites icon (on click - redirect to [Favorite Books page](#211-favorite-books-page))
- Profile Dropdown with Username
  <br/> Nested components:
  - [Profile](#214-profile-page)
  - Sign out button
    <br/> Requirements:
    - on click:
      - sign user out
      - redirect to the [Home page](#22-home-page)

### 2.1.2 Inputs:

#### Nickname

- should be unique.
- length should be from 3 to 20 symbols
- only Latin characters (A-Z, a-z)
- without whitespaces
- on change
  - if account with this nickname already exists - show an error text below input and set border color of input to red

#### Email

- should be unique.
- should contain several parts:

  - Recipient name
    - maximum of 64 characters long
    - Uppercase and lowercase Latin characters (A-Z, a-z)
    - Digits from 0 to 9
    - Special characters such as ( ! # $ % & ' \* + - / = ? ^ \_ ` { | )
  - @ symbol
  - Domain name
    - may be a maximum of 253 characters
    - Uppercase and lowercase Latin characters (A-Z, a-z)
    - Digits from 0 to 9
    - A hyphen (-)
    - A period (.) (used to identify a sub-domain)
  - Top-level domain
    - A period (.)
    - Uppercase and lowercase Latin characters (A-Z, a-z)

- on change
  - if account with this email already exists - show an error text below input and set border color of input to red

#### Password

- the field must be hidden (replaced by '\*' symbol) for privacy
- Validation:
  - Minimum 8 characters
  - maximum 253 characters
  - At least one letter, one number and one special character ( ! # $ % & ' \* + - / = ? ^ \_ ` { | )
- Nested components:
  - show icon
    - on click - show input value
- if password doesn't meet requirements - show an error text below input and set border color of input to red

#### Password confirmation

- the field must be hidden (replaced by '\*' symbol) for privacy
- Validation:
  - the password must match the value entered by the user in **password input**
- Nested components:
  - show icon
    - on click - show input value
- if password doesn't meet requirements - show an error text below input and set border color of input to red

#### Search Input

- perform a throttling (search on every key press and show results)
  - timeout 1000ms
- Nested components:
  - search icon
  - input
  - search button
    - disabled if input empty
    - on click - re-requests search with input value

### 2.1.3 Buttons

#### "Add to favorites"/"Remove from favorites" button

- **Authorized User**
  - on click
    - Add/Remove this book from favorites.
      - if book was previously added to favorites
        - if backend request respond successfully
          - remove this book from favorites
          - change icon to empty state
        - if backend request failed
          - display error alert
      - if book was NOT previously added to favorites
        - if backend request respond successfully
          - add this book to favorites
          - change icon to filled state
        - if backend request failed
          - display error alert
- **Unauthorized User**
  - Open Sign up Page.

#### "Add Note" button

- Authorized User.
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
      - on any request failure - error alert
      - cancel button (close modal window)
- Unauthorized User.
  - Open sign up Page.

#### Add participants button

- on click
  - show [search input](#search-input)
    - should perform search by username
  - if no users found - show "No users with this nickname were found"
  - if user is found - show checkbox
    - on click - set checkbox to "checked" state
  - apply button
    - on click
      - hide search input and apply selected users to list of participants
      - show the list of [added users](#216-user-component)
  - cancel button
    - on click
      - hide search input without applying selected users to list of participants

#### Create Room button

- on click
  - **Authorized User**
    - open the **room creation form**
      <br/> Nested components:
      - inputs:
        - room name
          - should be unique - ?
        - book title
          - on change
            - perform search with books title and author
            - throttling (perform a search by every key press and show results)
        - date of the meeting (type=date)
      - [Add participants button](#add-participants-button)
      - private room switch
      - disclaimer (if you set your room to private - users have to send join requests, and they aren't able to join your room themselves)
      - submit button (send POST request to BE)
        - on submit succeed - success alert
        - on any request failure - error alert
  - **Unauthorized User**
    - link to the registration/authorization page.

### 2.1.4 Search results components

#### Results per page

- 10 results by default
  - if results total count is less or equal 10 - don't show this block
- Nested components:
  - buttons with available search results per page:
    - 10/20/30
- if no results found
  - don't display this component

#### Pagination

- Should be rendered if count of search results is more then selected [results per page](#results-per-page)
- Number of pagination items **(results pages)** = _total number of search results_ divided by _number of [results per page](#results-per-page)_
- Nested components:
  - first page ("<<") button
    - disabled if **first** results page is opened
    - on click
      - load **first** results page
  - previous page ("<") button
    - disabled if **first** results page is opened
    - on click
      - load **previous** (current - 1) results page
  - links of page numbers
    - current page number should be highlighted
    - on click
      - load selected results page
  - next page (">") button
    - disabled if **last** results page is opened
    - on click
      - open **next** (current + 1) results page
  - last page (">>") button
    - disabled if **last** results page is opened
    - on click
      - open **last** results page

#### Book Component

- on click
  - open [Book Page](#28-book-page)
- Nested components:
  - cover
  - name
  - author
  - description
  - rates total count
  - rating
    - value from 0 to 5
    - show average rating from all user's ratings of this book
  - [favorites button](#add-to-favoritesremove-from-favorites-button)
  - "View" button
    - on click - Open [Book Page](#28-book-page)

#### No results found

Shows when no results was found

Nested components:

- static text

### 2.1.5 Book page component

- Nested components:
  - cover
  - name
  - author
  - description
  - [favorites button](#add-to-favoritesremove-from-favorites-button)
  - [add note button](#add-note-button)
  - More books of this Author button
    - on click
      - redirect to the [search page](#27-search-books-page) with author applied to input

### 2.1.6 User component

Nested components:

- avatar
- nickname

### 2.1.7 Footer

Nested components:

- the year of app creation
- copyright
- link to the github repository

### 2.1.8 Alerts:

Nested components:

- checkmark icon
- message text
- close icon
  - on click
    - close alert

#### Success:

- green background
- timeout:
  - default timeout - **3000ms**
    - autoclose alert after timeout expires

#### Error:

- red background
- timeout:
  - no timeout
    - close alert only on close icon click

### 2.1.9 Loader

Shows when any request to server is in progress and waiting to response to display any other elements

Nested components:

- loader icon (spinner)

---

## 2.2 Home page

Requirements:

- Route - `/` (root)

Nested Components:

### 2.2.1 [Header](#211-header)

### 2.2.2 Static Section

Nested components:

- project name
- description

### 2.2.3 About us

Nested components: <br/>
Blocks describing the main functionality of the application

1. **Join**

- section name
- icon
- description
- button
  - on click:
    - **authorized user** - redirect to the [Notes page](#210-notes-page)
    - **unauthorized user** - redirect to the registration/authorization page

2. **Communicate**

- section name
- icon
- description
- button
  - on click:
    - **all types of users** - redirect to the [Rooms page](#29-search-rooms-page)

3. **Have fun**

- section name
- icon
- description
- button
  - on click:
    - **all types of users** - redirect to the [Search Books page](#27-search-books-page)

### 2.2.4 Our Heroes

Nested components:

- blocks with information about the developers of the app
  - photo
  - first & last name
  - description

### 2.2.5 [Footer](#217-footer)

---

## 2.3 Sign up page

Used for creating personal accounts using email

Nested components:

### 2.3.1 [Header](#211-header)

### 2.3.2 Page title

### 2.3.3 Sign up form

Nested components:

1. Inputs:

- [Nickname](#nickname)
- [Email](#email)
- [Password](#password)
- [Password confirmation](#password-confirmation)

2. Submit button

- on click
  - send confirmation letter to user's email to confirm registration
  - redirect on [Confirmation Page](#24-confirmation-page)

### 2.3.5 Link to the Sign In page

- on click - redirect to [Sign In page](#24-sign-in-page)

### 2.3.6 [Footer](#217-footer)

---

## 2.4 Confirmation Page

After creating a new account user sees that page

Nested components:

### 2.4.1 [Header](#211-header)

### 2.4.2 Page title

### 2.4.3 Info Text:

Nested components:

- static text
- link to the mail provider
  <br/> e.g. if user had been registered with `@gmail.com` domain, show the `https://mail.google.com/` link below

### 2.4.5 [Footer](#217-footer)

---

## 2.5 User created Page

After user verify his email (clicked on link on [Confirmation page](#24-confirmation-page)) user redirect on this page.
<br>
Nested components:

### 2.5.1 [Header](#211-header)

### 2.5.2 Page title

### 2.5.3 Static text

### 2.5.4 Link to [Home Page](#22-home-page)

### 2.5.5 [Footer](#217-footer)

---

## 2.6 Sign In page

Used for authorization with email and password

Nested components:

### 2.6.1 [Header](#211-header)

### 2.6.2 Page title

### 2.6.3 Sign in form

Nested components:

1. Inputs

- [Email](#email)
- [Password](#password)

2. Submit button

- on click
  - send `/login` request to the server
    - if there is account with this email and password is correct
      - redirect to [Profile Page](#214-profile-page)
    - if there is no account with the entered email address
      - show an error text below input and set border color of input to red

3. Link to the Sign Up page

- on click - redirect to [Sign Up page](#23-sign-up-page)

### 2.6.4 [Footer](#217-footer)

---

## 2.7 Search Books Page

Nested components:

### 2.7.1 [Header](#211-header)

### 2.7.2 Search Bar

Nested components:

- [Search input](#search-input)
  - should perform search both by authors and book names
- sorting selectors:

  - if no sorting were selected
    - show default text
  - on select value
    - display text with selected sorting type
    - selector with sorting options appends
  - sorting types:
    - publish year
      <br> options:
      - newest - default
      - oldest
    - rating
      <br> options:
      - asc - default
      - desc
    - author name
      <br> options:
      - A-Z - default
      - Z-A
    - title
      <br> options:
      - A-Z - default
      - Z-A

- [Results per page](#results-per-page)
- if no results found
  - show [No results found component](#no-results-found)

### 2.7.3 Search Results Section

- List of [books components](#book-component)

### 2.7.4 [Pagination](#pagination)

### 2.7.5 [Footer](#217-footer)

---

## 2.8 Book Page

### 2.8.1 [Header](#211-header)

### 2.8.2 [Book info](#215-book-page-component)

Additional requirements:

- [add note button](#add-note-button)
  - on click
    - show success alert with link to **[Note page](#211-note-page) of this book**

### 2.8.3 Book Rooms Info:

- static text
  - variant 1 - if there is no available rooms for this book
  - variant 2 - if there is available rooms for this book
- if there is available rooms for this book
  - count of available rooms of this book.
- [create room button](#create-room-button)
- Link to [Rooms page](#29-search-rooms-page)
  - on click
    - **Authorized User**
      - Open [Rooms page](#29-search-rooms-page) with search by selected book
    - **Unauthorized User**
      - Open [Sign up Page](#23-sign-up-page).

### 2.8.4 Reviews:

Nested components:

1.  Add review button
    - on click
      - **Authorized User**
        - show **Review form**
          <br/> Nested components:
          - rating - from 0 to 5
          - textarea with review message
          - spoiler checkmark (true/false)
          - submit button (send POST request to BE)
            - on submit succeed - success alert
            - on any request failure - error alert
      - **Unauthorized User**
        - Open sign up Page.
2.  Reviews list
    - User can see only 10 reviews by default
    - load more reviews on scroll to bottom
    - if user left review on this book before
      - display their review on the top
      - highlight review with background
    - **Review Component**
      <br/> Nested components:
      - user's avatar
      - nickname
      - date of review sent
      - count of total likes and dislikes
      - like/dislike icons
        - on click
          - **Authorized user**:
            - color of icon changes
            - count of likes/dislikes increments
            - if clicks the same icon once again
              - color sets to default
              - count of likes/dislikes decrements
            - if click on the opposite icon
              - color of previously selected icon sets to default
              - count of previously selected likes/dislikes decrements
              - count of selected likes/dislikes increments
              - color of selected icon changes
          - **Unauthorized user**
            - Open sign up Page
      - review's description
        - if description lines count is more than **10**
          - show **show more button**
            - on click
              - expand all hidden content
              - show **hide button**
                - on click
                  - show **show more button**
        - if marked as a spoiler
          - user sees "Read spoiler" button
          - content is hidden
          - on click - show content

### 2.8.5 [Footer](#217-footer)

---

## 2.9 Search Rooms page

### 2.9.1 [Header](#211-header)

### 2.9.2 Page title

### 2.9.3 Search Bar

Nested components:

- [Search input](#search-input)
  - should perform search by room name
- sorting selectors:

  - if no sorting were selected
    - show default text
  - on select value
    - display text with selected sorting type
    - selector with sorting options appends
  - sorting types:
    - meeting date
      <br> options:
      - newest - default
      - oldest
    - number of participants
      <br> options:
      - asc - default
      - desc

- [Results per page](#results-per-page)
- filtration checkbox

  - my rooms

- if no results found
  - show [No results found component](#no-results-found)

### 2.9.4 [Create Room button](#create-room-button)

### 2.9.6 List of Rooms

#### **Room component**

Nested components:

- room name
- book cover
- book title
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
        - link to the sign up page.

### 2.9.7 [Pagination](#pagination)

### 2.9.8 [Footer](#217-footer)

---

## 2.10 Room page

### 2.10.1 [Header](#211-header)

### 2.10.2 Room info

Nested components:

- book cover
- book name
- book author
- description
- [favorites button](#add-to-favoritesremove-from-favorites-button)
- More books of this Author button
  - on click
    - redirect to the [search page](#27-search-books-page) with author applied to input
- Learn more button
  - on click
    - redirect to [book page](#28-book-page)
- unique name of the room
  - **Room owner**
    - edit button
      - on click - open edit form of name of the room
- all type of users, **EXCEPT Room owner**
  - **"Join room"/"Request join" ("Leave room"/"Cancel request") button**
    - on click
      - **Authorized User**
        - show success alert
        - if room is public
          - add (remove) user to(from) participants list
          - change button text to "Leave room" ("Join room")
        - if room is private
          - send join request to room owner
          - change button text to "Cancel request" ("Request join")
      - **Unauthorized User**
        - redirect to [Sign Up page](#23-sign-up-page)

### 2.10.3 Meeting info

Nested components:

- date
- name of the day of the week
- time of the meeting
  - according user's timezone
- link to the zoom meeting

### 2.10.4 List of participants

Nested components:

- **All types of user:**
  - total number of participants
  - List of **[Participants](#216-user-component) component**
- **Room owner:**
  - Remove user button
    - on click
      - remove user from participants list
  - **Membership requests component:**
    - List of users sent join requests
      <br/> Nested components:
      - [User info](#216-user-component)
      - Buttons:
        - Add
          - on click
            - add user to room
        - Decline
          - on click
            - remove user from Membership requests list
  - [Add participants button](#add-participants-button)

### 2.10.5 [Footer](#217-footer)

---

## 2.11 Favorite books page

- Available only for **Authorized users**
- The page is private

### 2.11.1 [Header](#211-header)

### 2.11.2 Page title

### 2.11.3 Books list

- List of [books components](#222-book-component)

### 2.11.4 [Footer](#217-footer)

## 2.12 Notes Page

- Only available to **Authorized users**
- Notes are not visible to other users

### 2.12.1 [Header](#211-header)

### 2.12.2 Page title

### 2.12.3 Search Bar

Nested components:

- [Search input](#search-input)
- sorting selectors:

  - if no sorting were selected
    - show default text
  - on select value
    - display text with selected sorting type
    - selector with sorting options appends
  - sorting types:
    - publish date
      <br> options:
      - newest - default
      - oldest
    - book author name
      <br> options:
      - A-Z - default
      - Z-A
    - book title name
      <br> options:
      - A-Z - default
      - Z-A
    - note title
      <br> options:
      - A-Z - default
      - Z-A

- [Results per page](#results-per-page)
- if no results found
  - show [No results found component](#no-results-found)

### 2.12.4 List of books with notes

- List of [books components](#book-component)
  - Additional requirements:
    - show count of notes for this book

### 2.12.5 [Pagination](#pagination)

### 2.12.6 [Footer](#217-footer)

---

## 2.13 Note Page

Shows notes for book that user opened

### 2.13.1 [Book Info](#215-book-page-component)

### 2.13.2 Notes list

Displays the list of note components sorted by creation date (from new to old)

**Note component** Nested components:

- title
- last edit date
- description
  - if description lines count is more than **10**
    - show **show more button**
      - on click
        - expand all hidden content
        - show **hide button**
          - on click
            - show **show more button**
- Edit button (requirements are the same as [here](#add-note-button))
  - Additional requirements:
    - open modal window with note form with filled in data
- Delete Note button
  - on click
    - show confirm message (modal window)
      - on cancel - close modal window
      - on delete - remove note from the list

### 2.13.3 [Footer](#217-footer)

---

## 2.14 Profile Page

- Available only for Authorized users

### 2.14.1 [Header](#211-header)

### 2.14.2 Page title

### 2.14.3 Profile info

Nested components:

- email input
  - is always disabled (user cannot change email)
  - show user's email in this field
- [nickname](#nickname)
- [old password](#password)
  - should match user's account password
- [new password](#password)
  - shouldn't be equal to the old password
- [password confirmation](#password-confirmation)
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

### 2.14.4 [Footer](#217-footer)

---

## 2.15 Not Found Page (404)

### 2.15.1 [Header](#211-header)

### 2.15.2 static text

### 2.15.3 [Footer](#217-footer)

---

## 2.16 Service Unavailable Page (503)

### 2.16.1 [Header](#211-header)

### 2.16.2 static text

### 2.16.3 [Footer](#217-footer)

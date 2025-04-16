## Frontend Tests

| Test Case ID | Test Description               | Preconditions  | Test Steps                                    | Expected Result                             | Pass/Fail | Notes                                   |
|--------------|---------------------------------|----------------|-----------------------------------------------|---------------------------------------------|-----------|-----------------------------------------|
| FE-001       | Loading                         | App opened     | Open frontend in browser                      | Everything loads without error              | ✅        |                                         |
| FE-002       | Like functionality              | User logged in | Click like on post                           | Frontend and backend update instantly      | ✅        | Should do nothing when logged out       |
| FE-003       | Comments section                | Post opened    | Click comment icon<br>Scroll comments<br>Submit a comment (logged in) | Comments section scrollable, new comment appears instantly | ✅        | Should not be able to comment if logged out |
| FE-004       | Post without image and tags     | Logged in      | Create a post without image or tags           | Post created, tags listed out if any       | ✅        |                                         |
| FE-005       | Post new file                   | Logged in      | Upload and post a file                        | File uploaded successfully, post appears without issues | ✅        |                                         |
| FE-006       | Post image from profile         | Private image in profile | Select private image<br>Try to post           | Prompt asks to make image public<br>Image becomes public and posts | ✅        |                                         |
| FE-007       | Search functionality            | Posts exist with tags and text | Search by tag<br>Search by text               | Relevant posts appear in both cases        | ✅        |                                         |
| FE-008       | Search post click-through       | Search results visible | Click a post in search results               | Post opens and behaves like main feed      | ✅        | Verify like, comment etc. still work    |
| FE-009       | User click-through              | Usernames visible | Click username                                | Redirect to profile<br>Edit buttons hidden if not own profile | ✅        |                                         |
| FE-010       | /profile page                   | Logged in      | Open /profile                                 | Profile info shown<br>Editable              | ✅        |                                         |
| FE-011       | Navbar behavior                 | Different login states | Observe navbar on main, account, login pages | Changes based on login status<br>Post only from main | ✅        | Dropdowns under account change         |
| FE-012       | About page                      | None           | Visit /about<br>Click download link           | Link opens in new tab<br>Images appear correctly | ✅        |                                         |

## Desktop Tests

| Test Case ID | Test Description                     | Preconditions             | Test Steps                                                                 | Expected Result                                                       | Pass/Fail | Notes                                              |
|--------------|--------------------------------------|---------------------------|----------------------------------------------------------------------------|------------------------------------------------------------------------|-----------|----------------------------------------------------|
| DT-001       | Loading                              | App installed             | Open desktop app                                                           | Everything loads without error                                        | ✅        |                                                    |
| DT-002       | Like functionality                   | User logged in            | Click like on a post                                                      | Frontend and backend update instantly                                 | ✅        | Should do nothing when logged out                 |
| DT-004       | Post without image and tags          | Logged in                 | Create post without image/tags                                            | Post appears, tags (if any) shown properly                            | ✅        |                                                    |
| DT-005       | Post new file                        | Logged in                 | Upload and post file                                                      | File uploads successfully, post appears                               | ✅        |                                                    |
| DT-006       | Post image from profile              | Private image in profile  | Select private image<br>Try to post                                       | Prompt to make image public<br>Then posts normally                    | ✅        |                                                    |
| DT-007       | Search functionality                 | Posts exist               | Search by tag<br>Search by text                                           | Relevant posts show up in both cases                                  | ✅        |                                                    |
| DT-010       | Profile page                        | Logged in                 | Open profile page                                                            | Info shown correctly<br>Editable if own profile                       | ✅        |                                                    |
| DT-013       | Create multiplayer lobby             | Logged in                 | Open multiplayer tab<br>Create new lobby                                  | Lobby is created<br>Lobby ID is displayed<br>Ready to accept players  | ✅        |                                                    |
| DT-014       | Send drawing data                    | In a multiplayer lobby    | Draw on canvas<br>Observe sync with other clients                         | Other players see drawing updates in near real-time                   | ✅        | Test with various brush types                     |
| DT-015       | Receive layer data                   | Other player drawing      | Wait while another player draws                                           | Layer data appears on canvas correctly                                | ✅        | Should be ordered correctly on layer stack        |
| DT-016       | Send chat message                    | In multiplayer lobby      | Type and send a chat message                                              | Message appears for all connected clients                             | ✅        |                           |
| DT-017       | Connect to server                    | App launched              | Enter server IP and refresh                                         | Connection successful<br>Lobby list or menu shown                     | ✅        | Handle timeout                      |


## Backend Tests

[client-test.html](https://github.com/TanyasiPills/ColorSync/blob/Backend/test/client-test.html) used for testing websocket and some html requests and tested using manual requests with postman and swagger.  

## Android Tests

The features were tested manually inside the app.
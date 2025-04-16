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

## Backend Tests

| Test Case ID | Test Description               | Preconditions  | Test Steps                                    | Expected Result                             | Pass/Fail | Notes                                   |
|--------------|---------------------------------|----------------|-----------------------------------------------|---------------------------------------------|-----------|-----------------------------------------|
| BE-001       | Login API                       | API deployed   | Send valid login POST request                 | 200 OK + token                              |           |                                         |
| BE-002       | Fetch user profile              | User logged in | Send GET request for profile                  | 200 OK + correct profile data               |           |                                         |

## Desktop Tests

| Test Case ID | Test Description               | Preconditions  | Test Steps                                    | Expected Result                             | Pass/Fail | Notes                                   |
|--------------|---------------------------------|----------------|-----------------------------------------------|---------------------------------------------|-----------|-----------------------------------------|
| DT-001       | App Launch                      | App installed  | Open desktop app                             | App opens without crash                     |           |                                         |
| DT-002       | File Upload                     | Logged in      | Select file and upload                       | File uploads correctly                       |           |                                         |

## Android Tests

| Test Case ID | Test Description               | Preconditions  | Test Steps                                    | Expected Result                             | Pass/Fail | Notes                                   |
|--------------|---------------------------------|----------------|-----------------------------------------------|---------------------------------------------|-----------|-----------------------------------------|
| AT-001       | App Launch                      | App installed  | Open Android app                             | App opens without crash                     |           |                                         |
| AT-002       | Notification                   | Logged in      | Trigger notification on post like            | Notification appears correctly               |           |                                         |

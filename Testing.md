<table>
  <thead>
    <tr>
      <th>Test Case ID</th>
      <th>Test Description</th>
      <th>Preconditions</th>
      <th>Test Steps</th>
      <th>Expected Result</th>
      <th>Actual Result</th>
      <th>Pass/Fail</th>
      <th>Notes</th>
    </tr>
  </thead>
  <tbody>

    <tr>
      <td colspan="8" style="background-color:#eee; font-weight:bold; text-align:center;">Frontend Tests</td>
    </tr>

    <tr>
      <td>FE-001</td>
      <td>Loading</td>
      <td>App opened</td>
      <td>Open frontend in browser</td>
      <td>Everything loads without error</td>
      <td></td>
      <td></td>
      <td></td>
    </tr>

    <tr>
      <td>FE-002</td>
      <td>Like functionality</td>
      <td>User logged in</td>
      <td>Click like on post</td>
      <td>Frontend and backend update instantly</td>
      <td></td>
      <td></td>
      <td>Should do nothing when logged out</td>
    </tr>

    <tr>
      <td>FE-003</td>
      <td>Comments section</td>
      <td>Post opened</td>
      <td>Click comment icon<br>Scroll comments<br>Submit a comment (logged in)</td>
      <td>Comments section scrollable, new comment appears instantly</td>
      <td></td>
      <td></td>
      <td></td>
    </tr>

    <tr>
      <td>FE-004</td>
      <td>Post without image and tags</td>
      <td>Logged in</td>
      <td>Create a post without image or tags</td>
      <td>Post created, tags listed out if any</td>
      <td></td>
      <td></td>
      <td></td>
    </tr>

    <tr>
      <td>FE-005</td>
      <td>Post new file</td>
      <td>Logged in</td>
      <td>Upload and post a file</td>
      <td>File uploaded successfully, post appears without issues</td>
      <td></td>
      <td></td>
      <td></td>
    </tr>

    <tr>
      <td>FE-006</td>
      <td>Post image from profile</td>
      <td>Private image in profile</td>
      <td>Select private image<br>Try to post</td>
      <td>Prompt asks to make image public<br>Image becomes public and posts</td>
      <td></td>
      <td></td>
      <td></td>
    </tr>

    <tr>
      <td>FE-007</td>
      <td>Search functionality</td>
      <td>Posts exist with tags and text</td>
      <td>Search by tag<br>Search by text</td>
      <td>Relevant posts appear in both cases</td>
      <td></td>
      <td></td>
      <td></td>
    </tr>

    <tr>
      <td>FE-008</td>
      <td>Search post click-through</td>
      <td>Search results visible</td>
      <td>Click a post in search results</td>
      <td>Post opens and behaves like main feed</td>
      <td></td>
      <td></td>
      <td>Verify like, comment etc. still work</td>
    </tr>

    <tr>
      <td>FE-009</td>
      <td>User click-through</td>
      <td>Usernames visible</td>
      <td>Click username</td>
      <td>Redirect to profile<br>Edit buttons hidden if not own profile</td>
      <td></td>
      <td></td>
      <td></td>
    </tr>

    <tr>
      <td>FE-010</td>
      <td>/profile page</td>
      <td>Logged in</td>
      <td>Open /profile</td>
      <td>Profile info shown<br>Editable</td>
      <td></td>
      <td></td>
      <td></td>
    </tr>

    <tr>
      <td>FE-011</td>
      <td>Navbar behavior</td>
      <td>Different login states</td>
      <td>Observe navbar on main, account, login pages</td>
      <td>Changes based on login status<br>Post only from main</td>
      <td></td>
      <td></td>
      <td>Dropdowns under account change</td>
    </tr>

    <tr>
      <td>FE-012</td>
      <td>About page</td>
      <td>None</td>
      <td>Visit /about<br>Click download link</td>
      <td>Link opens in new tab<br>Images appear correctly</td>
      <td></td>
      <td></td>
      <td></td>
    </tr>

    <tr>
      <td colspan="8" style="background-color:#eee; font-weight:bold; text-align:center;">Backend Tests</td>
    </tr>

    <!-- Add backend tests here -->

    <tr>
      <td colspan="8" style="background-color:#eee; font-weight:bold; text-align:center;">Desktop Tests</td>
    </tr>

    <!-- Add desktop tests here -->

    <tr>
      <td colspan="8" style="background-color:#eee; font-weight:bold; text-align:center;">Android Tests</td>
    </tr>

    <!-- Add android tests here -->

  </tbody>
</table>

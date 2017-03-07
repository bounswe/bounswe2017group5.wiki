> **This page is currently a draft. We will improve it soon.**

# **Use case #1**: 
**Name**: Registration <br>

**Actor(s)**: Unregistered users <br>

**Preconditions**: Go the website in the browser. <br>

**Description**: An unregistered user is only allowed to view some public groups in homepage.In order to use the system with every attributes such that commenting on posts, having a personal news feed, the user wants to register to the system. <br>

**Steps**:
* User will click to register button.
* Select an e-mail address and password. There should not be another account with this address and the password must be 8-32 char long. Password must contain at least one uppercase letter and a special character. The registration conditions.
* Receives confirmation e-mail.
* Clicks on the confirmation link.
* Account will be created.

**Postconditions**:
* The unregistered user becomes a registered user.
* User shall be able to log into the system.


# **Use case #2**: 

**Name**: Sharing a Post <br>

**Actor(s)**: Registered User <br>

**Preconditions**: User must be logged in. <br>

**Steps**:

* User clicks his profile button.
* Profile page is shown.
* User selects a group from his/her group list.
* The  Group page is shown.
* User clicks the box just above the share button.
* User writes post’s content and can add other materials(video,  picture) to his/her post.
* User click the share button.
* System takes information, share it on the group page.

**Postconditions**:

* Post is shared on the group page as the user wants.
* If this page is ended up in success, the user is directed to the group page which he/she just shared a post.

# **Use Case #3**:

**Name**: Change Profile Information <br>

**Actor(s)**: Registered Users <br>

**Preconditions**: User must be logged in. <br>

**Steps**: 

* User clicks his/her profile button.
* On his/her profile page, the user clicks "Edit Profile Info".
* On the new page, the user selects the information type he/she wants to change.
* If the changed information is not valid as it stands, this will be reported 
  by red color and "Save Changes" button will be grayed out.
* When all the changes are valid, the user clicks "Save Changes" to save the changes.

**Postconditions**:
* User has successfully changed his profile information which is possibly visible
  to other users.


# **Use Case #4**:

**Name**: Handling a case of forgotten password <br>

**Actor(s)**: Registered user <br>

**Preconditions**: There should be no open session on the client. <br>

**Description:** A registered user resets his/her password when he/she is not able to login to his/her account since he/she cannot remember the password.

**Steps**: 
* User opens the login page.
* User presses the password recovery button.
* A password recovery page comes up and asks the user to input his/her registered e-mail account.
* User gives the required information and confirms.
* System sends an e-mail, which includes a link to help user reset his/her password, to the specified account.
* User clicks on the link.
* A new page comes up and asks the user his/her new password. The user must select a password that fulfills the password conditions specified on “Use case #1”. This password must be entered twice.
* User gives the required information and confirms. 
* User is lead to the home page.

**Postconditions:**
* The new password has to replace the old one immediately.
* User can login safely with his/her new password.

# **Use Case #5**:

**Name**: Search a Group <br>

**Actor(s)**: Registered and Unregistered User <br>

**Goal**: Search topic that you want to join. <br>

**Preconditions**: Both registered and unregistered users can search. <br>

**Steps**:
* User clicks on the search button and write keyword.
* There can be more than one options which are in different categories such as groups, users, and so on.
* User see the results.

**Postconditions**:
* System will search the groups with the criteria that user writes and show the results to the user.

# **Use Case #6**:

**Name**: Ban Account <br>

**Actor(s)**: Moderator <br>

**Goal**: Ban account of ill-behavior user <br>

**Preconditions**:  Moderator has authority <br>

**Steps**:
* Moderator determine the ill-behavior user.
* Moderator take away this kind of user’s power and ban it.

**Postconditions**:
* There is no ill-behavior user in the system after blocking.

# **Use Case #7**:

**Name**: Follow a Topic <br>

**Actor(s)**: Registered User <br>

**Goal**: Join a group where you share the interest. <br>

**Preconditions**: Group must be a public one.

**Steps**:
* User searches an interest group. (see Use Case #5)
* User clicks on the Join button.

**Postconditions**:
* System should change the "Join" button into a "Joined" one immediately.
* User should be able to contribute to the group's contents.

#**Use Case #8**:

**Name**: Follow a Topic <br><br>
**Actor(s)**: Registered User <br><br>
**Goal**: Join a group where you share the interest. <br><br>
**Preconditions**: Group must be a private one.

**Steps**:
* User searches an interest group. (see Use Case #5)
* User clicks on the Ask to Join button.

**Postconditions**:
* System should change the "Join" button into a "Joined" one when the moderator approves the user.
* User should be able to contribute to the group's contents.

# **Use Case #9**:

**Name**: Create a Group <br>

**Actor(s)**: Registered User <br>

**Goal**: Creation of a new group<br>

**Preconditions**:  User must be logged in. <br>

**Steps**:
* On the main page, user clicks on "Create More Groups".
* On the newly opened page, user enters a name and  a description.
  If the user wants, s/he can invite other registered members to the 
  group and set an background image, add tags etc.
* If all parameters are valid, user clicks on "Create Group".If some parameter
  is not valid the button will be grayed out and the reason will be given in red. 

**Postconditions**:
* A new group is created.



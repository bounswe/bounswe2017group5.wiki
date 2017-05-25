# Test Case #1
<br> **Test Case ID:** 1
<br> **Title:** Registration
<br> **Description:** Testing if a non-member can sign up to the system
<br> **Related Requirement(s):** 1.1.2.1
<br> **Designed by:** Murat Karaman
<br> **Designed date:** 7/5/2017
<br> **Precondition(s):** 
* User must have a valid e-mail and password

<br> **Steps**


| Step |  Test Steps | Test Data | Expected Result | Actual Result | Status (Pass/Fail) | Notes |
| ------------- | ------------- | -------------   | ------------- | -------------      |  ------------- |  ------------- |
| 1  |User enters to the website   |URL   |Homepage will be shown   |       |    | 
| 2  |User will sign up   |'Sign Up Now!' button    |Sign up page will be shown   |       |    |    | 
| 3  |User will enter his/her username   |username = "murat131"   |   |       |    |    |
| 4  |User will enter his/her e-mail   |e-mail = "murat0431@gmail.com"    |   |       |    |    |
| 5  |User will enter his/her password   |password = "karamurat131"    |   |       |    |    |
| 6  |User will sign up   |'Sign Up' button    |A verification mail will be sent to the user's mail   |       |    |    |
| 7  |User activates the account   |Activation link in the mail    |The account has been activated   |       |    |    |

<br> **Postcondition(s):**
* User became a member of the website and has his/her own account.

# Test Case #2
<br> **Test Case ID:** 2
<br> **Title:** Changing password
<br> **Description:** Testing if a member can change his/her own password
<br> **Related Requirement(s):** 1.1.1.10
<br> **Designed by:** Murat Karaman
<br> **Designed date:** 7/5/2017
<br> **Precondition(s):** 
* User must be logged in and must know his/her previous password

<br> **Steps**


| Step |  Test Steps | Test Data | Expected Result | Actual Result | Status (Pass/Fail) | Notes |
| ------------- | ------------- | -------------   | ------------- | -------------      |  ------------- |  ------------- |
| 1  |User wants to see privacy settings link  |Link in the right corner of the page with his/her name on it   |Pop-up will be displayed   |       |    | 
| 2  |User wants to see privacy settings   |'Privacy Settings ' button    |Profile Options page will be shown   |       |    |    | 
| 3  |User will change his/her password  |Change password button    |Change password page is shown   |       |    |    |
| 4  |User will enter his/her previous password   |previous password = "karamurat131"    |   |       |    |    |
| 5  |User will enter his/her new password twice  |new password = "karamurat132"    |   |       |    |    |
| 6  |User will complete the process   |Change button   |The password has been updated |       |    |    |

<br> **Postcondition(s):**
* User has a new password.


# Test Case #3
<br> **Test Case ID:** 3
<br> **Title:** Create a Group
<br> **Description:** Testing if a member can create his/her interest group
<br> **Related Requirement(s):** 1.1.1.7
<br> **Designed by:** Murat Karaman
<br> **Designed date:** 7/5/2017
<br> **Precondition(s):** 
* User must be logged in

<br> **Steps**



| Step |  Test Steps | Test Data | Expected Result | Actual Result | Status (Pass/Fail) | Notes |
| ------------- | ------------- | -------------   | ------------- | -------------      |  ------------- |  ------------- |
| 1  |User wants to create a new group   |'Create More Groups' button    |Create A group page is displayed   |       |   |    | 
| 2  |User enters group name   | group name = "karamurat street fight"   |   |       |    |    |
| 3  |User enters a group description   |group description = "This group is only for real fighters"    |   |       |    |    |
| 4   |User enters group tags   |group tags = "kavgacı","mevzu"    |   |       |    |    |
| 5   |User  enters location |location = "Bayrampaşa"    |   |       |    |    |
| 6  | User adds a photo  | photo   |   |       |    |    |
| 7  |User wants to complete the creating group process   |Create button    | The new group has been created and group page is displayed  |       |    |    |

<br> **Postcondition(s):** 
* User has created a new group with his/her desired group name description etc.

# Test Case #4
<br> **Test Case ID:** 4
<br> **Title:** Share a Post
<br> **Description:** Testing if a member can share a post
<br> **Related Requirement(s):** 1.1.1.6
<br> **Designed by:** Murat Karaman
<br> **Designed date:** 7/5/2017
<br> **Precondition(s):** 
* User must be logged in

<br> **Steps**

<br>

| Step |  Test Steps | Test Data | Expected Result | Actual Result | Status (Pass/Fail) | Notes |
| ------------- | ------------- | -------------   | ------------- | -------------      |  ------------- |  ------------- |
| 1  |User goes to the group |Group button = "karamurat street fight"    |"karamurat street fight" page is displayed   |       |   |    | 
| 2  |User enters the description of the post   | description = "There is a new street fight game is coming.Check the poster!!"   |   |       |    |    |
| 3  |User wants to add a photo   |Media link below the description |A new window appears where user can select the photo   |       |    |    |
| 4   |User chooses the photo  |local path of the photo |   |       |    |    |
| 5   |User  wants to share |Share button|The post is shared with other group members   |       |    |    |



<br> **Postcondition(s):** 
* User has shared a new post which contains a description and media.

# Test Case #5
<br> **Test Case ID:** 5
<br> **Title:** Joining a Group
<br> **Description:** Testing if a member can join a group
<br> **Related Requirement(s):** 1.1.1.7.1
<br> **Designed by:** Murat Karaman
<br> **Designed date:** 7/5/2017
<br> **Precondition(s):** 
* User must be logged in

<br> **Steps**

<br>

| Step |  Test Steps | Test Data | Expected Result | Actual Result | Status (Pass/Fail) | Notes |
| ------------- | ------------- | -------------   | ------------- | -------------      |  ------------- |  ------------- |
| 1  |User goes to the group |'Group button' = "karamurat street fight"    |"karamurat street fight" page is displayed   |       |   |    | 
| 2  |User joins the group | 'Join' button   |User joined the group   |       |    |    |

<br> **Postcondition(s):** 
* User will receive notifications whenever there is a new activity in the interest group.

# Test Case #6
<br> **Test Case ID:** 6
<br> **Title:** Searching
<br> **Description:** Testing if a member searches for a topic or a keyword
<br> **Related Requirement(s):** 1.1.1.8
<br> **Designed by:** Gonul AYCI
<br> **Designed date:** 8/5/2017
<br> **Precondition(s):** 
* User must be logged in.
* Registered user is viewing the public and private page and able to see the search bar

<br> **Steps**

| Step |  Test Steps | Test Data | Expected Result | Actual Result | Status (Pass/Fail) | Notes |
| ------------- | ------------- | -------------   | ------------- | -------------      |  ------------- |  ------------- |
| 1  |User finds and clicks the search bar |  | User will be find a search bar successfully |       |    | 
| 2  |User types a keyword | keyword: "Metal" | Autocomplete offers group names "Metal", "Metallica", "Heavy Metal" and user names "Metalcocuk", "Metal2222" |       |    |    | 
| 3  |User chooses one of the relevants and clicks on it| "Metal" | Loads "Metal" search results screen (group page) |       |    |    |
| 4  |User clicks search and views search results |  | Search results are displayed |       |    |    |

<br> **Postcondition(s):**
* User sees a contribution that matches the given searching query.

# Test Case #7
<br> **Test Case ID:** 7
<br> **Title:** Delete a post
<br> **Description:** Testing if a member deletes his/her unwanted post(s)
<br> **Related Requirement(s):** 1.1.1.11
<br> **Designed by:** Gonul AYCI
<br> **Designed date:** 8/5/2017
<br> **Precondition(s):** 
* User must be logged in.
* User should be in the page where he/she created the post.

<br> **Steps**

| Step |  Test Steps | Test Data | Expected Result | Actual Result | Status (Pass/Fail) | Notes |
| ------------- | ------------- | -------------   | ------------- | -------------      |  ------------- |  ------------- |
| 1  |Registered User finds the delete button at the top of his/her post. | URL | The system opens a message box which asks the user if he/she really wants to delete for confirmation. |       |    | 
| 2  |“Yes” button is clicked | "Yes" button | The post is removed from the related topic page and the user profile page. |       |    |    | 

<br> **Postcondition(s):**
* The post will be removed from the group page and post list of the user who created it.

# Test Case #8
<br> **Test Case ID:** 8
<br> **Title:** Add a comment
<br> **Description:** Testing if a member adds a comment to a post or a comment
<br> **Related Requirement(s):** 1.1.1.12
<br> **Designed by:** Gonul AYCI
<br> **Designed date:** 8/5/2017
<br> **Precondition(s):** 
* User must be logged in.

<br> **Steps**

| Step |  Test Steps | Test Data | Expected Result | Actual Result | Status (Pass/Fail) | Notes |
| ------------- | ------------- | -------------   | ------------- | -------------      |  ------------- |  ------------- |
| 1  |User goes to the page where the topic/comment he/she wants to comment on | "Metal" page | Page of the topic/comment is shown |       |    |
| 2  |User finds the post/comment | "Can someone help me about buying a new guitar?" | Text of post is shown |       |    |    |  
| 3  |User clicks on the reply button | "Reply" button |A text box appears |       |    |    | 
| 4  |User writes the comment on the text box| "Do you have any feature that you prefer specifically on guitar? "  | Loads the comment |       |    |    |
| 5  |User saves the comment he/she made | "Save" button | Comment is saved and displayed on post |       |    |    |

<br> **Postcondition(s):**
* The comment will be visible by everyone using the system.
* The comment will be saved to contributions page of the commenting user.

# Test Case #9
<br> **Test Case ID:** 9
<br> **Title:** Logout from the system
<br> **Description:** Testing if a member logout from the system
<br> **Related Requirement(s):** 1.1.1.13
<br> **Designed by:** Gonul AYCI
<br> **Designed date:** 8/5/2017
<br> **Precondition(s):** 
* User must be logged in.

<br> **Steps**

| Step |  Test Steps | Test Data | Expected Result | Actual Result | Status (Pass/Fail) | Notes |
| ------------- | ------------- | -------------   | ------------- | -------------      |  ------------- |  ------------- |
| 1  |Registered User clicks "Logout" at the top of the page | | The system opens a message box which asks the user if he/she really wants to log out for confirmation. |       |    | 
| 2  |User clicks on the Yes button | "Yes" button | The user logged out successfully and sees log in page |       |    |    | 

<br> **Postcondition(s):**
* The registered user logged out from the system.

# Test Case #10
<br> **Test Case ID:** 10
<br> **Title:** Login to the system
<br> **Description:** Testing if a member login to the system
<br> **Related Requirement(s):** 1.1.1.14
<br> **Designed by:** Gonul AYCI
<br> **Designed date:** 8/5/2017
<br> **Precondition(s):** 
* User must be registered to the system

<br> **Steps**

| Step |  Test Steps | Test Data | Expected Result | Actual Result | Status (Pass/Fail) | Notes |
| ------------- | ------------- | -------------   | ------------- | -------------      |  ------------- |  ------------- |
| 1  |User registers to the system and enters website | URL | Homepage is displayed |       |    |
| 2  |User finds and clicks on Login | | User shows Login page and username&password fields are appeared on the page |       |    |    |  
| 3  |User enters username | username = "gonul" |  |       |    |    | 
| 4  |User enters password| password = "12345" |  |       |    |    |
| 5  |User clicks on Login button |  "Login" button | The user logged in successfully and sees the recommended page|       |    |    |

<br> **Postcondition(s):**
* The user logs in successfully to the system.
* The user shows recommended pages, post, and so on.
* The user creates/searches/joins a group, changes his/her account settings.


# Test Case #11
<br> **Test Case ID:** 11
<br> **Title:** Leaving a Group
<br> **Description:** Testing if a member can leave a group
<br> **Related Requirement(s):** 1.1.1.15
<br> **Designed by:** Yaşar Fatih Enes Yalçın
<br> **Designed date:** 8/5/2017
<br> **Precondition(s):** 
* User must be logged in
* User must be the member of the group

<br> **Steps**

<br>

| Step |  Test Steps | Test Data | Expected Result | Actual Result | Status (Pass/Fail) | Notes |
| ------------- | ------------- | -------------   | ------------- | -------------      |  ------------- |  ------------- |
| 1  |User goes to the group |'Group button' = "Leavers are Believers"    |"Leavers are Believers" group page is displayed   |       |   |    | 
| 2  |User leaves the group | 'Leave' button   |User leaved the group   |       |    |    |

<br> **Postcondition(s):** 
* User will not receive any notification from the group, anymore.

# Test Case #12
<br> **Test Case ID:** 12
<br> **Title:** Change Privacy Option of a Post
<br> **Description:** Testing if a member changes privacy options of his/her post to public/private.
<br> **Related Requirement(s):** 1.1.1.4
<br> **Designed by:** Yaşar Fatih Enes Yalçın
<br> **Designed date:** 8/5/2017
<br> **Precondition(s):** 
* User must be logged in.
* User should be in the page where he/she created the post.

<br> **Steps**

| Step |  Test Steps | Test Data | Expected Result | Actual Result | Status (Pass/Fail) | Notes |
| ------------- | ------------- | -------------   | ------------- | -------------      |  ------------- |  ------------- |
| 1  |Registered User finds "Change Privacy" button at the top of his/her post. | URL | The system opens a message box which asks the user what to change. |       |    | 
| 2  |“Public” section is clicked | "Public"/"Group Private" option buttons | User can change from "Group Private" to "Public". |       |    |    | 
| 3  |“Done” button is clicked | "Done" button | The post can be seen by anyone. |       |    |    | 

<br> **Postcondition(s):**
* The post will be public and anyone can see the post, whether a member or not.

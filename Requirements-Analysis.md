### Glossary

* **System:** Software that can be used through the web or mobile applications. 
* **Member:** The user who registered into system with his/her password and e-mail.
* **Non-member:** The user who use the system without log in.
* **Post:** A comment, picture or other media that is posted on the user’s profile page.
* **User-Friendly:** Software interface that is compatible with its user's ability to use it easily and successfully.
* **Encryption:** The process of encoding passwords in such a way that only authorized parties can access it.
* **Database:** An organized collection of data.
* **Password:** A sequence of characters used for user authentication to access their account.
* **Follower:** Person who subscribe to someones's content so he/she can receive them.
* **News Feed:** List of newly published content on a website or application.
* **Interest Group:** Group of people who wants to share contents and talk about a specific interest.
* **Ill-behaving user:** User who use the system in an undesired way, annoy other users and share inappropriate contents.  
* **Moderator:** Person who manages an interest group and takes care of problems occured in that group.
* **Pop-up Ads:** A form of online advertising that are intended to attract web traffic or capture email addresses.
* **Registration Process:** Process for non-members including filling the e-mail box, choosing a password and clicking the verification mail that has been sent to non-member's e-mail.
* **Third Parties:** An entity that is involved in some way in a system that is primarily between two other entities.
* **Verification Mail:** An e-mail that is sent to non-members' e-mail address during registration process.


### Requirements

1) **Functional Requirements**  
&nbsp;&nbsp;1.1) **User-side Requirements**  
&nbsp;&nbsp;&nbsp;&nbsp;1.1.1) **Members**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.1.1.1) Members shall be able to create items of interest in the forms of video, text, and image..  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.1.1.1.1) Members shall be able to interact with these items of interest and contribute their own materials to the subject at hand.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.1.1.2) Members shall be able to choose the areas that they’re interested in.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.1.1.3) Members shall be able to browse the news feed that is created for themselves. (see 1.2.2)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.1.1.4) Members should be able to set privacy options for the content they created. They should be able to hide their content from non-members or from some other members in the community.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.1.1.5) Members should be able to choose the other members that are mentioned in “1.1.1.4”.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.1.1.6) Members should be able to create text, image or video content. The content created by members will be named “post”s in this document.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.1.1.6.1) Content owners should be able to set privacy options.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.1.1.7) Members should be able to create interest groups.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.1.1.7.1) Members can subscribe to interest groups to receive notifications whenever there is a new activity.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.1.1.7.2) Members shall be able to invite others to join groups.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.1.1.7.3) Members should be able to see members of an interest group.    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.1.1.8) Members should be able to search through contents.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.1.1.9) Members should be able to report ill behaviour or abusive usage.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.1.1.10) Members shall be able to change their passwords whenever they want. They shall also be able to reset their passwords through some security measures in case they forget it.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.1.1.11) Members should be able to delete unwanted posts.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.1.1.12) Members should be able to add a comment to a post or comment.    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.1.1.13) Members should be able to log out from the system.      
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.1.1.14) Members should be able to log in to the system.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.1.1.14) Members should be able to leave a group.    
&nbsp;&nbsp;&nbsp;&nbsp;1.1.2) **Non-members**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.1.2.1) Non-members should be able to register and login to become a member user.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.1.2.2) Non-members should be able to see only the contents which are set to be public. (see 1.1.1.3).  
&nbsp;&nbsp;&nbsp;&nbsp;1.1.3) **Moderators**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.1.3.1) Moderators should be able to see the abuse reports.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.1.3.2) Moderators should be able to ban ill-behaving users.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.1.3.3) Moderators should be able to remove unwanted posts.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.1.3.4) Moderators should organize the content ,so people ,who searched not exactly same but similar content , can find each other.  
&nbsp;&nbsp;1.2) **Application-side Requirements**  
&nbsp;&nbsp;&nbsp;&nbsp; 1.2.1) The application might suggest interest groups to members.  
&nbsp;&nbsp;&nbsp;&nbsp; 1.2.2) The application should create a “news feed” that will include content that has matching tags with user’s interests.  
&nbsp;&nbsp;&nbsp;&nbsp; 1.2.3) A more user-friendly and easy-to-learn rather than a complex and complicated-looking design should be preferred, so more people will be able to use the system effectively.  
&nbsp;&nbsp;1.2.4) **Content Specific Requirements**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.2.4.1) Every content created by users should have a comments section.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.2.4.2) Users should be able to attach semantic tags to interest items.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.2.4.3)Contents should not contain any adult content.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.2.4.4)Contents which contain links to non-secure sites should be removed or banned before becoming readable by other members.  
2) **Non-functional Requirements**  
&nbsp;&nbsp;2.1) **Availability**  
&nbsp;&nbsp;&nbsp;&nbsp;2.1.1) Web application should be compatible with popular web browsers such as Google Chrome, Mozilla Firefox, and Opera.  
&nbsp;&nbsp;&nbsp;&nbsp;2.1.2) Application default language should be English.  
&nbsp;&nbsp;&nbsp;&nbsp;2.1.3)In the next stages, the application for IoS and Android should be published.  
&nbsp;&nbsp;2.2) **Security**  
&nbsp;&nbsp;&nbsp;&nbsp;2.2.1) System should not share private user information such as email and password with third parties.  
&nbsp;&nbsp;&nbsp;&nbsp;2.2.2) System shall encrypt all passwords and then store them in the database.  
&nbsp;&nbsp;&nbsp;&nbsp;2.2.3) System shall send a verification mail to users just after their registration process.  
&nbsp;&nbsp;2.3) **Reliability**  
&nbsp;&nbsp;&nbsp;&nbsp;2.3.1) The system should recover itself at most in an hour in the case of failure.  
&nbsp;&nbsp;&nbsp;&nbsp;2.3.2) The system should not be accept&nbsp;&nbsp;pop-up ads, even standard advertisements.  
&nbsp;&nbsp;2.4) **Annotations**  
&nbsp;&nbsp;&nbsp;&nbsp;2.4.1)Content should be able to be annotated using W3C web annotation protocol.  

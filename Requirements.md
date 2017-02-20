> **This page is currently a draft. We will improve it soon.** <br>

1) **Functional Requirements**<br />
  1.1) **User-side Requirements**<br />
    1.1.1) **Members**<br />
      1.1.1.1) Members shall be able to create items of interest.<br />
        1.1.1.1.1) Members shall be able to interact with these items of interest and contribute their own materials to the subject at hand.<br />
        1.1.1.1.2) Members shall be able to annotate heritage items.<br />
      1.1.1.2) Members shall be able to choose the areas that they’re interested in.<br />
      1.1.1.3) Members shall be able to browse the news feed that is created for themselves. (see 1.2.2)<br />
      1.1.1.4) Members should be able to hide their content from non-members or some other specific people.<br />
      1.1.1.5) Members should be able to choose the specific people that are mentioned in “1.1.1.4”.<br />
      1.1.1.6) Members must be able to create text, image or video content. The content created by members will be named “post”s in this document.<br />
        1.1.1.6.1) Content owners should be able to set privacy options.<br />
      1.1.1.7) Members must be able to create interest groups.<br />
        1.1.1.7.1) Members can subscribe to interest groups to receive notifications whenever there is a new activity.<br />
        1.1.1.7.2) Members shall be able to invite others to join groups.<br />
        1.1.1.7.3) Members should be able to see members of an interest group. <br /> 
      1.1.1.8) Members should be able to search through contents.<br />
      1.1.1.9) Members should be able to report ill behaviour or abusive usage.<br />
      1.1.1.10) Members shall be able to change their passwords whenever they want. They shall also be able to reset their passwords through some security measures in case they forget it.<br />
    1.1.2) **Non-members**<br />
      1.1.2.1) Non-members must be able to register and login to become a member user.<br />
      1.1.2.2) Non-members should not be able to see hidden content (see 1.1.1.3).<br />
    1.1.3) **Moderators**<br />
      1.1.3.1) Moderators should be able to see the abuse reports.<br />
      1.1.3.2) Moderators should be able to ban ill-behaving users.<br />
      1.1.3.3) Moderators should be able to remove unwanted posts.<br />
      1.1.3.4) Moderators should organize the content ,so people ,who searched not exactly same but similar content , can find each other.<br />
  1.2) **Application-side Requirements**<br />
     1.2.1) The application might suggest interest groups to members.<br />
     1.2.2) The application must create a “news feed” that will include content that has matching tags with user’s interests.<br />
     1.2.3) A simple rather than complex design should be preferred, so more people will be able to use the system effectively.<br />
  1.2.4) **Content Specific Requirements**<br />
      1.2.4.1) Every content created by users must have a comments section.<br />
      1.2.4.2) Users should be able to attach semantic tags to interest items.<br />
      1.2.4.3)Contents should not contain any adult content.<br />
      1.2.4.4)Contents which contain links to non-secure sites should be removed or banned before becoming readable by other members.<br />
2) **Non-functional Requirements**<br />
  2.1) **Availability**<br />
    2.1.1) Web application should be compatible with popular web browsers such as Google Chrome, Mozilla Firefox, and Opera.<br />
    2.1.2) Application default language should be English.<br />
    2.1.3)In the next stages, the application for IoS and Android should be published.<br />
  2.2) **Security**<br />
    2.2.1) System should not share private user information such as email and password with third parties.<br />
    2.2.2) System shall encrypt all passwords and then store them in the database.<br />
    2.2.3) System shall send a verification mail to users just after their registration process.<br />
  2.3) **Reliability**<br />
    2.3.1) The system should recover itself as soon as possible in the case of failure.<br />
    2.3.2) The system should not be accept  pop-up ads , even standard advertisements.<br />
  2.4) **Annotations**<br />
    2.4.1)Content must be able to be annotated using W3C web annotation protocol.<br />
    2.4.2) A web browser plugin (Firefox) that enables users to create and visualize annotations for cultural heritage must be provided.<br />

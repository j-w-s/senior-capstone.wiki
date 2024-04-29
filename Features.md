### Information about our features will be periodically updated, with any changes logged in our changelog. Its construction is ongoing.

***

# User Authorization

Authorization guard is a security feature that checks a user's role before granting access to certain parts of the website. This ensures that only authorized users can access restricted areas of the application.

## User Roles

Authorization guard is a security feature that checks a user's role before granting access to certain parts of the website. Our authorization guard has been updated to handle user roles and permissions appropriately. People will be granted access to parts of the website based on these roles.

## Unauthorized Redirection

![image](https://github.com/j-w-s/senior-capstone/assets/69388380/4f1bc340-3f22-46ef-b3dd-0e776058f56f)

In cases where a user attempts to access a part of the website without the necessary permissions, the application implements a redirection mechanism. If a user without the appropriate role tries to access a restricted area, they are automatically redirected to a specified route, such as the login page or a custom error page. This redirection is handled by the authorization guard, ensuring that unauthorized access attempts are thwarted and users are guided to appropriate areas of the application.

***

# User Login Portal
We offer a secure and straightforward way for users to access their accounts via our login portal.

![Screenshot 2024-01-23 at 00-57-48 Animal Adopt](https://github.com/j-w-s/senior-capstone/assets/69388380/b4a35a06-7ff7-4892-9c4f-0857167663a7)

## Forgot Password 
![Screenshot (395)](https://github.com/j-w-s/senior-capstone/assets/69388380/89ecdae4-4872-44fd-914e-5eea3294cd7f)

Users may request to change the password associated with their account by using our "Forget Password?" modal. After submitting the form, an email will be sent to them with steps to reset their password.

## User Sign-Out

Users are now able to sign out of and log into other accounts.

***

# Account Creation Portal
Users may create new accounts for use on our platform via our registration portal.

![image](https://github.com/j-w-s/senior-capstone/assets/69388380/947860cc-06e6-4250-be00-5a0383c9083d)

Users may also upload their own profile picture, or choose one of the default ones

![Register Profile Picture](https://github.com/j-w-s/senior-capstone/blob/sprint-3/animal-web-app/src/assets/RegisterProfilePicture.png)




***


# User Messaging
Users now have access to a messenger component in our application. This allows users to interact with each other to schedule appointments or just reach out for more information about a post.

![Screenshot 2024-01-23 at 00-59-46 Animal Adopt](https://github.com/j-w-s/senior-capstone/assets/69388380/5824deea-bfe2-4a28-9bb6-2e410306809d)

## Contact List
The left side of the interface displays a list of recent contacts. Users can click on a contact to view their profile and start a conversation. The selected contact's information is highlighted to indicate that they are currently active.

## Conversation Thread
On the right side of the interface, users can view the conversation thread with the selected contact. The conversation history is displayed chronologically, with the latest messages appearing at the bottom. Each message includes the sender's name, the message content, and the timestamp indicating when the message was sent.

## Message Input Field
At the bottom of the interface, users can type a message into the input field and press the "Send" button to send it. The sent message appears in the conversation thread immediately after being sent.

## Search Functionality
In addition to the main messaging interface, there is a search bar at the top of the interface. This allows users to search for specific messages within the conversation thread. This is currently limited to conversation threads, so at the current moment, users cannot search for contacts in their contacts list.

***

# Explore

Users have the ability to view pets that are up for adoption via the explore page. This allows users to easily find pets they may be interested in adopting.


![explore-1](https://github.com/j-w-s/senior-capstone/assets/80844596/19558c9d-877d-4b50-9bc9-02d2c8c64319)


## Filtering

The sidebar of the explore page is located on the left-hand side of the screen. This contains dropdown menus for filtering the viewable animal cards in the explore page. The menus currently include animal type and breed. They both work, but currently not together at this time. There is also a 'Clear Filters' button below these dropdown menus for clearing any filter settings previously selected.


![exploreDropdowns](https://github.com/j-w-s/senior-capstone/blob/sprint-4/animal-web-app/src/assets/exploreDropdowns.png)


## Pet Information Modal

To add interactivity to the page, upon clicking a pet posting the user will see a modal like the one below filled with the important information needed for potential pet owners to know if the posted pet is right for them. This was changed to be a "More Info" button in the bottom right corner of the pet posting. This was done for clarity and to fix an issue with the modal popping up when clicking the kebab to edit or delete a post. Users can also click the 'Interested? Notify Owner' button to notify the owner of the post that he/she is interested in the animal.


![explore-more info](https://github.com/j-w-s/senior-capstone/assets/80844596/6f4ccb4c-8b24-49db-bc8c-ade50bfacb46)
 

## Top Bar

The top bar of the explore page is located above the animal cards. This bar includes Create and Search functionality. The 'Create' button is located to the left of the search bar. This button allows the user to create an animal card for a pet he/she is posting for adoption. The search bar to the right allows the user to search for specific animal cards. Once the user types a specification relating to an animal card, he/she can click the 'Search' button to carry out the search.

## Bottom Bar

The bottom bar of the explore page contains page number at the center. These numbers can be clicked by the user to navigate to a desired page. There are also arrow buttons at the left and right-hand side of the bar. When the left arrow button is clicked, the user will navigate to the previous page. If the right arrow button is clicked, the user will navigate to the next page. The arrow buttons are grayed-out when there is not another page to navigate to. The page numbers also reflect what page you are currently on and shift as you move pages.

## Create

As mentioned before, the 'Create' button allows the user to create a new animal card for a pet he/she is posting for adoption. When this button is clicked, a pop-up is displayed to the user. This pop-up contains many fields that the user can enter his/her pet's information into. These fields include animal name, owner name, animal type, animal breed, color, animal weight, animal sex, temperament, about, primary image, location, zip code, adoption status, date of birth, and vaccination status. The animal weight, zip code, and adoption status fields have default values of 0. The animal sex field has a male and female button selection. The primary image for the animal can be edited by uploading an image of the user's choice from their own file system. The date of birth field contains a calendar button to allow the user to select the date via a calendar. The vaccination status field contains a default value of false.


![explorecreate-1](https://github.com/j-w-s/senior-capstone/assets/80844596/2ad7f0cf-73c0-4ad7-a808-9f59c9c2795c)

![explorecreate-2](https://github.com/j-w-s/senior-capstone/assets/80844596/095c24f8-fb53-49e6-9380-79bfe3108623)


At the bottom of the create pop-up, there is an 'Add Animal' button and a 'Cancel' button. Add Animal will post the animal card to the explore page so long as all of the form fields are properly filled. Otherwise, Add Animal will be greyed out and unavailable to the user. Cancel will close the create pop-up. If the user were to click 'Create' after clicking 'Cancel', the progress from the last creation will remain. The create pop-up also includes a scroll bar on the right-hand side for reaching the remaining fields and buttons.


![explorecreate-3](https://github.com/j-w-s/senior-capstone/assets/80844596/e080a20d-8864-4a6f-8aff-dcad1619ed21)


## Kebab Menu

Every animal card currently contains a kebab menu. This menu is greyed-out unless the user that made the post is currently signed-in. When the kebab button is clicked, a dropdown menu for the selected post displays with the option to click 'Edit' or 'Delete'. 


![explore-kebab](https://github.com/j-w-s/senior-capstone/assets/80844596/f17fecf3-69e2-457f-89cf-60f2bfd6810d)


When the 'Edit' button on the kebab menu is clicked, the modal displaying the animalCreateForm pops up with the information of that animal card. These fields can be edited and submitted to the animal card when the 'Update' button is clicked. Clicking the 'Cancel' button in the editing menu will cancel changes made to the post. Clicking the 'Delete' button in the kebab menu will remove the animal card from the explore page. Clicking the kebab button of the dropdown menu again will close it. Errors currently persist regarding edit that must be addressed in the future.


![exploreedit](https://github.com/j-w-s/senior-capstone/assets/80844596/caac7c9f-32c7-4ea7-b4e8-3fcc7bf77fc2)


***

# Groups
Users have the ability to form their own groups, and be apart of other groups. This allows our users to come together as a community and be apart of groups they like. 
There are several aspect to groups in our website, allowing a streamlined Group Creation process, Group Management Process, and Permissions Editing.

![Groups Selection Screen](https://github.com/j-w-s/senior-capstone/blob/sprint-4/animal-web-app/src/assets/GroupSelectionScreen.png)

## Groups Creation
By clicking the Top Most card on the groups page, you will be brought to a groups creation page. Here you can define all the basic information for your group you want to create. When creating the group, you are prompted to select or upload an image. There are a few pre-defined images you may use, or you can use your very own!

![Groups Creation Screen](https://github.com/j-w-s/senior-capstone/blob/sprint-4/animal-web-app/src/assets/GroupCreationScreen.png)


## Manage Group
By clicking on one of your groups, it will bring you to the manage group page. Users have the ability to look at and view the groups they have created or are apart of. This page also allows users to add or remove other users to the group by using their account Username. This page is the central point for all group data. The updating of Group Information can be done here, such as updating the: Group Name, Group Description, and Group Location. The group image can also be changed here, by uploading your own image. We store the image securely and instantly update your groups image!


![Group Management Screen](https://github.com/j-w-s/senior-capstone/blob/sprint-4/animal-web-app/src/assets/GroupManagementScreen.png)



This screen allows for deleting a group, which will remove all users from the group and permanently delete it.

When deleting a group, a confirmation is needed from the user.
The word 'delete' must be typed into the text field to confirm the deletion of the group.


![Group Delete Confirmation](https://github.com/j-w-s/senior-capstone/blob/sprint-4/animal-web-app/src/assets/GroupDeleteConfirmation.png)


## Groups Permissions
This page is where the permissions for each user is the group is displayed and can be updated. By default, the Owner(person who created the group) has all permissions and can do anything to the group. Other members, by default, are given no permissions when being added to a group. The Owner or someone with permission to edit permissions, will be able to set the permissions for each user. The current permissions that exist for a group are:
- addUserPerm
- removeUserPerm
- editInfoPerm
- deleteGroupPerm
- updatePermsPerm
- isOwner

The isOwner permission defines the owner for the group. Only one person can have the isOwner permission at a time, due to a checking mechanism put in place. When obtaining the isOwner permission, the group is then added to the users ownedGroups. This allows the user to interact and work with the group across the website.


![Group Permissions Screen](https://github.com/j-w-s/senior-capstone/blob/sprint-4/animal-web-app/src/assets/GroupPermissionsScreen.png)

***

# Document Template Creation
There is a choice to create document templates for groups you own and for your account to send to people. The idea is 'create once, use many'. When going to the Creation page for Templates, you choose to go to the page to create a template for a group or individual.

![DocumentTemplateMainPage](https://github.com/j-w-s/senior-capstone/blob/sprint-5/animal-web-app/src/assets/createTemplateMainPage.png)

## Document Template For Groups
You can create and send templates for groups that you own. All templates that your owned groups own will be showed on the left side of the page. On the right side of the page, you can create a new document template for a group. You must choose which one of your owned groups you want to make the template for when you create the template. There can be any number of fields in a template, as there is no limit. 

![DocumentTemplateGroupPage](https://github.com/j-w-s/senior-capstone/blob/sprint-5/animal-web-app/src/assets/groupTemplateCreationPage.png)

## Document Template For Individuals
You can create and send templates from one user to another user as well. This will help with those one on one interactions and adoption processes, where you would like the person adopting to provide information. These templates are tied to the actual account the user is logged into. These templates follow the same 'create once, use many' to allow users to send out the same template multiple times to save time recreating the same template. This page is the same as the groups template creation page, but doesn't require you to choose a group, since the templates on this page are created for individuals.

![DocumentTemplateUserPage](https://github.com/j-w-s/senior-capstone/blob/sprint-5/animal-web-app/src/assets/userTemplateCreationPage.png)

## View and Send Document Templates
You have the ability to review and send these templates to other users, either sending it from a group template or individual. You can see all of the input field types for the template to determine what information is being requested. The template data is shown at the top of the page and goes down as necessary. The Users who has been sent the template show up at the bottom. Here we can send the template to different users and see their status on the template. The user's name, username, and status are updated to the template creator to let them know if a document was submitted. Once the user who received the template submits a document, a button appears for the original creator to let them view the information.

![DocumentViewTemplatePage](https://github.com/j-w-s/senior-capstone/blob/sprint-5/animal-web-app/src/assets/viewDocumentTemplate.png)

***

# Document Editing and Submitting
Users are given the ability to receive document templates and fill them out to submit back as documents. The user is able to see the templates that they have received from other users and groups on their Document Editor Page. This page also shows the documents currently being worked on by the user as well as the submitted documents that they have sent to the original senders of the templates. When a new template is sent to the user, then the user will see it in the Recieved Templates section, where the user can click the button and a document will be generated from the template. The document can now be edited by the user, saved, and submitted. Once submitted, the document can no longer be edited by either the creator or sender.

![DocumentEditorMainPage](https://github.com/j-w-s/senior-capstone/blob/sprint-5/animal-web-app/src/assets/documentEditorPage.png)

## Document Editing
Documents are edited by opening and viewing them. With a document open, you can fill out the information as requested by the template creator. The user has the options to save the template and come back later to finish it, as well as the option to submit the document to the orginal sender of the template used to create the document.

![DocumentEditorEditPage](https://github.com/j-w-s/senior-capstone/blob/sprint-5/animal-web-app/src/assets/editDocumentPage.png)


***

# Account Information
Users can now see their account information from the "Settings" menu. They can also change their account information from the same page.

![Profile Information Screen](https://github.com/j-w-s/senior-capstone/blob/sprint-4/animal-web-app/src/assets/newProfileSettings.png)

## Seeing Information
In the "Settings" menu there are "Profile" and "Account" side tabs. The "Profile" tab shows the users profile picture, display name, and biography. The "Account" tab shows the users first name, last name, and email. The fields automatically populate if a user is logged in. Zipcode was added in account information.

![Account Information Screen](https://github.com/j-w-s/senior-capstone/blob/sprint-4/animal-web-app/src/assets/newAccountSettings.png)

## Changing Information
Under each field showing account information is a "Change" button. Users can type into a field and press the "Change" button to change whatever field they typed in for their account. Pressing this then prompts the user with a modal asking for confirmation before changing the information. Clicking "Confirm" on the modal that pops up after clicking change automatically updates the users information in Firebase if applicable.

![Change Confirmation Modal](https://github.com/j-w-s/senior-capstone/blob/sprint-3/animal-web-app/src/assets/InformationChangeModal.png)

# Notifications
User now have a notifications side bar on the dashboard. This sidebar will show the user the most recent message received and who sent it when accessing the dashboard. The sidebar will also show the content and sender of any new messages received while the user was on the website. The sender and content are displayed on a carousel within the sidebar. This allows the user to scroll through their notifications on the sidebar. Currently only worked for messages but plan on making it work for posts as well.

***

# Dashboard

![image](https://github.com/j-w-s/senior-capstone/assets/69388380/ba21fc68-b4b8-4264-831b-70554b7d8d55)

## Navigation Widgets

The dashboard contains widgets for navigation to critical features of the site. Clicking on a widget will automatically re-direct the user.

## Customization

The dashboard is customizable and allows for the preview of components available in the application, including the scheduler.

## Notifications Manager

Users can easily view new notifications about posts, forums, and more.

***

# Forums
![Screenshot 2024-03-25 at 07-25-55 Animal Adopt](https://github.com/j-w-s/senior-capstone/assets/69388380/812f39e1-5825-4ec3-b7fc-91101aec4dcb)

## Posting
Threads can be created by a user through text inputs for a title, tags (which are each separated by a comma), and the proper content of the thread itself. Once finished a user submits the thread where it is then dynamically updated and added to the forum listing.

## Threads
The forum contains each thread separately, with each thread keep track of its own internal data and also containing references to the documents containing the data of every comment that has been posed to it.

### Commenting
As is typical of various online forums, users may interact with each other on these threads via comments.

## Editing Threads and Comments
Threads and comments can be edited by the user that had created said thread or comment only as the edit button will only appear for posts that are the same user id as the poster. Once edited, the changes are then made to the chosen item in the database however it does require a manually reloading of the page to properly show these changes.
***

# Map
![image](https://github.com/j-w-s/senior-capstone/assets/69388380/a4aa3419-69cb-4424-95a7-376802500ef2)

Users may now access an interactive map containing local parks, organizations, and businesses for reference. Group leaders will be able to create one beacon per group, and by interacting with beacons on the map, users will be able to view relevant information and leave reviews.

***

# Scheduler

![image](https://github.com/j-w-s/senior-capstone/assets/69388380/231f1d5b-0ebc-403a-a419-d29c041ddf82)

Users may schedule and manage appointments for various activities on the site via the scheduler's Calendar and Appointments tab. Clicking on 'Show Appointments' spawns a modal box with information regarding the appointments for that date.

***
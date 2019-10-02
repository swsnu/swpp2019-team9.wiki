Change history
============
Rev. 1.0 2019-10-02 - initial version

Project Abstract
==============
Modern Society is full of distractions, and because of them many individuals fail to totally dive into their tasks as they planned to. ‘Fever Time’ keeps track of how long a user intended to work, and checks the user's work efficiency and duration.  Our software uses machine learning technology to identify and keep track of user behavior while they were in ‘fever mode’. It checks whether the user was out of the desk, sleeping, playing around, or truly concentrated on the work. ‘Fever time’ also includes several additional features to help users become motivated and dive into their tasks. It stores data for the users to observe their past daily records, which will give them an objective evaluation on how they have been doing. ‘Fever time’ also includes friend list and group formation. By this feature, we encourage users who prefer studying in groups to share their daily records with their group members, and study in a more motivating and joyful environment. Every group has a leaderboard, ranking members in the order of their true work time, and we expect that this would make a competitive environment. This competitional feature would give fun and stimulation to each of the group members to truly concentrate on their tasks

Customer
==================
Anyone who wants to measure the real time they focused on something and spend their time more productively could be aided by this software. People who want to measure their study time, work time, or reading time are potential customers of this software. Also, some can measure how much time they wasted playing with their computer or mobile phones by measuring the true time they were in front of these devices playing games or watching Youtube videos. On this document, we will specify the customers to those who want to measure their real concentrated working time or study time.


Competitive Landscape
=================
Many applications already exist ready for customers who are easily distracted by their phones or computers. These applications also have high demands by the customers. For example, ‘Focus Timer’ was the #1 Productivity app in Korea for 62 weeks in a row. There are many other apps that try to challenge modern society distractions, such as ‘Forest’, ‘AppDetox’, ‘ClearLock’, and ‘Focus’. However, all of these applications share a huge flaw. These applications don’t know what the user is doing, and only checks the time received by the user. Even if the user takes a nap or play around while the app is running, the app make records as if the user did their work during that time. Unlike these passive applications, we wanted to make an active service that gives feedback to the users behaviors. Our service added a feature to check the user’s behavior in order to detect and record whether the user is truly doing their task or not. We expect that this additional feature would give a credible data to both the user themselves, and to the user’s group members. This credibility would make an objective evaluation on how the user performed, and make a fair competition between group members.

User Stories
==================
### Feature 1 : Start Recording Fever Time
    - Actor : User
    - Preconditions : Logged in, on GoFever page
    - Triggers : User press Go Fever button
    - Scenario:
        1. The page takes goal time as input
        2. There is choice of category.
    - Exception: When user left goal time empty or filled with negative value 
                      or category is not selected.
    - Acceptance Test:

        Given the user has filled goal time with positive integer and category is selected

        When the user clicks Go Fever button

        Then the user will be redirected to fever mode recording page.

    - Iteration :  Sprint 3
### Feature 2: Show Current Fever Time information
    - Actor : User
    - Preconditions : Logged in, Recording Fever time
    - Triggers : User is redirected to fever mode recording page.
    - Scenario:

        1. The page displays Fever time duration of current session, random 
               motivational Quotes, last taken image of user and average fever rate 
               of last 10 min using emoji.

        2. There is show camera button when pressed show real time image 
               taken from camera.

    - Exception: When image source is lost.
    - Acceptance Test:

        Given the user is on recording page (fevermode page).

        When the user click show camera button

        Then the user can see real time image from the camera source in popup.

    - Iteration : Sprint 3

### Feature 3: Distraction Detecting Alarm
    - Actor : User
    - Preconditions : Logged in, Recording Fever time, Alarm is turned on
    - Triggers : When user is distracted
    - Scenario:

        1. The page displays Fever time information.

        2. There is Alarm On/off button that user can press.

    - Exception: When alarm is turned off.
    - Acceptance Test:

        Given user is recording fevermode and Alarm is on.

        When the user is distracted by using phone or looking radically away 
             from study zone (predefined zone where task is thought to be conducted )

        Then the user can see warning message in popup.

    - Iteration : Sprint 3

### Feature 4: End Recording of Fever Time
    - Actor : User
    - Preconditions : Logged in, Recording Fever time (on Fevermode page)
    - Triggers : When user clicks end fever button
    - Scenario:

        1. The page displays Fever time information.

        2. There is end fever button

    - Exception: When the user leave the page before clicking end fever button
    - Acceptance Test:

        Given user is recording fevermode

        When the user clicks end fever button.

        Then the user can view time duration of total session and fever time, 
             with average fever rate.

        And the user can also view Restart fever button

        When restart fever button is clicked 

        Then the user is redirects to go fever page.

    - Iteration : Sprint 3

### Feature 5: View past fever time records
    - Actors : User
    - Precondition : User is logged in
    - Trigger: Mydata button on the head bar is clicked
    - Scenario:
        1. Display Cumulative Bar Graph (x = time unit(day, week ,month), y = fever time) 
               that is composed with fever time of each category per time unit.
        2. Time unit selecting button (Daily, Weekly, Monthly) exist on top of graph.
        3. Small Print and save button at the side of graph
    - Exception: No past record exist for the user.
    - Acceptance test

        Given the user have past records. 

        When the user click Daily/Weekly/Monthly option 

        Then the Cumulative Bar Graph change the time unit 
            to Day/Week/Month respectively. 
        
        And the user can view total fever time per Day/Week/Month.

    - Iteration : Sprint 4

### Feature 6: View Group Info
    - Actors : User
    - Precondition : User is logged in and on the friend page.
    - Trigger: A group in the group list is clicked
    - Scenario:
        1. User can view group leaderboard and comment section.
        2. Group leaderboard displays sorted nicknames and fever time in descending 
               order of fever time. 
    - Exception: Change in group information not affecting user's view 
                     due to delayed propagation
    - Acceptance test:

        Given I am logged in to the site and a member of a group

        When I click on group in group list 

        Then I get moved to group info page only accessible to group member

        Then I can view Group leaderboard and comment section

    - Iteration : Sprint 4

### Feature 7: View Social List
    - Actors : User
    - Precondition : User is logged in
    - Trigger : Social tab is clicked
    - Scenario :
        1. Social tab page shows the user's friend list and group list.
        2. Also the user can use friend invitation and deletion
                making a group on this page. 
    - Exception: When the user is not in any group or has no friends
    - Acceptance Test:

        Given the user is logged in

        When the user click on Social tab 

        Then the user can view group list showing all the groups name he/she is in.

        And the user can view friend list with delete button beside friends name

        When the user press friending list 

        Then the user can view all friend requests

    - Iteration : Sprint 4

### Feature 8:  Send Friend Invitation
    - Actor : User
    - Preconditions : User is logged in and on social info page
    - Trigger : When the user click add friend button
    - Scenario :
        1. The user type ID of a friend and press send invitation.
        2. That ID is added to friending list
        3. The user ID is also added his/her friending list.
        4. After the other user accept invitation, They will be a friend each other.
    - Exception

        When user try to add already friended user 

        When user try to add invalid account

    - Acceptance test

        Given I am logged in to the site

        When I press add friend and type ID of a friend and press send invitation

        Then invitation is sent to typed ID and that ID is added to friending list 
             of mine and I'm added to his/her friending list

        When invitation is accepted by other user 

        Then that user is added to my friend list and I am added to his/her friend list

        And now they are visible in leaderboard.

    - Iteration : Sprint 4

### Feature 9:  Delete Friend
    - Actor : User
    - Preconditions : User is logged in, have valid friends on social page
    - Trigger : Click delete friend button beside friend name on the friend list
    - Scenario:
        1. The page display friend list on tab on the left side
        2. Friend ID is shown on the friend list and there is delete button beside them
    - Exception: When the friend have deleted account already(invalid friend)
    - Acceptance Test:

        Given the user is logged in to the site and have valid friend to be deleted

        When the user presses delete button beside friends name in friend list

        Then popup show "Delete friend?" with yes and no button

        When I press yes

        Then Friend is deleted from my friend list.

        When I press no 

        Then popup disappears and friend list is unchanged

    - Iteration : Sprint 4

### Feature 10: Leave Group
    - Actor : User
    - Preconditions : User is logged in, and a member of a goup
    - Trigger : User click leave group button
    - Scenario:
        1. The page shows group information and leave group button
    - Exception: When the user is the only member in the group
    - Acceptance test:

        Given the user is logged in to the site and in group detail page

        When the user click leave group button

        Then popup show "Get out of group?" with yes and no button

        When the user press yes

        Then the user is removed from the group and redirected to group list page.

        When I press No

        Then Popup disappears.

    - Iteration : Sprint 5

### Feature 11: Send Group invitation
    - Actor : User
    - Preconditions : User is logged in , in a group and on group detail page
    - Trigger : User clicks add group member button
    - Scenario:
        1. When the user clicks add group member then popup shows 
                list of friends not in the group
        2. The user can select one of the friend in the list to send invitation.
    - Exception:

        When friend already joined the group

        When the group reached maximum number of group member

        When the friend reached maximum number of group for group list

    - Acceptance Test:

        Given the user is logged in, and member of a group with valid friend

        When the user clicks add group member

        Then popup shows friend list which is not in the group

        When the user select one of friends in friend list.

        Then Friend joins group, and group is added to friend's group list 

        And friend's info is included to group leaderboard

    - Iteration : Sprint 5

### Feature 12:  Make New Group
    - Actor : User
    - Precondition : the user is logged in and in a group
    - Trigger : User presses make group button
    - Scenario
        1. The page displays all the group that user is in
        2. On left side page shows all friend of user and new friend invitation
    - Exception: When there is another group with same name. 
                 When maximum number of group is reached for user
    - Acceptance Test:

        Given user is logged in and user's group is below maximum number of group possible

        When user click make group button

        Then Popup shows up with field to type title and list of users friend 
             that user can click and select

        Given user type non-duplicate name for the group

        When User click confirm group

        Then the group is made and redirected to new group detail page

    - Iteration : Sprint 4

### Feature 13: Group Leaderboard
    - Actor : User
    - Precondition : User is logged in and a member of group
    - Trigger : User click group name in groups page
    - Scenario:
        1. The page display list of groups that the user is a member of.
        2. Beside group name there is ID of group member 
                  with longest fever time duration for the week
    - Exception : When all group members haven't studied.
    - Acceptance test:

        Given the user is logged in, and  is a member of a group

        When I click group name in group list 

        Then I can view Leaderboard for the group which can be ordered by either 
             total fever time or concentration percentage showing member's ID

    - Iteration : Sprint 5

### Feature 14: Add Group Comment
    - Actor : User
    - Precondition: User is logged in and in a group and on group detail info page
    - Trigger : When User clicks add comment button
    - Scenario
        1. The page displays past comments
        2. The page has textbox to type comment and there is add comment button beside it.
        3. For user's comment there is edit and delete button
    - Exception : When comment box is empty
    - Acceptance Test:

        Given the user filled comment box.
        When the user presses add comment button

        Then comment is added to past comments.

    - Iteration : Sprint 5

### Feature 15: User login
    - Actor : User not logged in
    - Precondition : The user is not logged in.
    - Trigger : When login button is clicked.
    - Scenario
        1. The page has two input blocks for ID and Password.
        2. When user type all block and click login button, user is logged in. 
    - Exceptions :

    The account name or the password is incorrect.

    Wrong password format

    - Acceptance Test :

    Given I am not logged in and on any of the public page. 

    When I click on the login button in the header

    Then I see login page.

    When I type user id and password and press login

    Then I get logged in and get redirected to root page

    And get permission to access my personal information 

    - Iteration : Sprint 2

### Feature 16: User logout
    - Actor : Users logged in
    - Precondition : The user is logged in.
    - Trigger : When logout button is clicked
    - Scenario
        1. When the logout button is clicked on any page user is logged out.
        2. User comes back to the main page.
    - Exceptions : When the user leaves the page before clicking logout button
    - Acceptance Test:

        Given I am logged in on any page.

        When I click the 'logout' button in the header.

        Then I should see login main page.

        And all authentication information is removed from the application.

    - Iteration : Sprint 2

### Feature 17: Sign-up
    - Actor : Possible users without account
    - Precondition : User is on Sign-up page
    - Trigger : When sign-up button is clicked
    - Scenario
        1. The page has four input blocks for ID, NickName, Password, Password Confirm.
        2. The page has two checkboxes for agreement for Terms of Use 
               and Collect and use of personal information
    - Exception : When ID already exists. Password doesn't meet requirements. 
                  When Password and password confirm is different. 
                  When Not all Check boxes are checked.
    - Acceptance test

        Given the customer has filled all fields appropriately and checked all checkboxes.

        When I click the 'Sign up' button.

        Then I can see 'Sign-up is completed' message popup.

        And I am redirected to root page with logged in status.

    - Iteration : Sprint 2

### Feature 18: Delete the account
    - Actor : User
    - Precondition : The user is logged in.
    - Trigger : 'Delete my account' button is clicked.
    - Scenario
        1. The user has to insert the password to delete account.
        2. After confirm is clicked. One more confirmation message is shown.
        3. After Yes is clicked, Deleting account is over.
    - Exceptions : Wrong password
    - Acceptance Test:

        Given I am logged in on my account page.

        When I click 'delete my account' button.

        Then I can see 'insert your password to delete your account' message.

        When I click 'confirm' button.

        Then I can see 'Are you sure?' message.

        When I click 'Yes' button.

        Then I can see 'The account is deleted' message.

        And I go back to main page.

    - Iteration : Sprint 2

### Feature 19: Changing User information
    - Actors : User
    - Precondition: User is logged in to site
    - Trigger: User press confirm change
    - Scenario
        1. The page has four input blocks for ID, NickName, Password, Password Confirm.
        2. ID is already filled with current ID and unchangeable.
        3. Nickname is already filled with current nickname and is changeable.
        4. Password and Password Confirm is empty block.
    - Exceptions: When the user doesn't fill all field. 
                  When password and password Confirm is different.
    - Acceptance Test:

        Given the user filled all field.

        When the user presses confirm change button.

        Then "information is changed" message will be shown as popup 

        And all user information will be updated

    - Iteration : Sprint 3

User Interface Requirements
============
![Alt text](https://user-images.githubusercontent.com/47180088/66024454-de290f80-e52e-11e9-827e-9c35f74ea749.png)

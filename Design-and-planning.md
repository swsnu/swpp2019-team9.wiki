Change history
-------
Rev. 1.0.0 2019-10-14 - initial version
<br>
Rev. 1.1.0 2019-12-06 - final version

System Architecture
--------
![Untitled-7a0c4241-10ec-4b64-95f0-84dc20f3b852](https://user-images.githubusercontent.com/47180088/66732936-c8a1d700-ee98-11e9-9485-1388b95be680.png)
- When the client connects to our url, they see the view implemented by react.
- In each page, the component request the necessary data through api using http request. At this time, axios library is used.
- When api is requested, logic codes written in model units are executed in django. The necessary storage data is called by accessing the database using mysql.

1.Model
---------
![Untitled-0c29edd7-010a-40bf-9fe0-02dc763e4171](https://user-images.githubusercontent.com/47180088/66732933-c770aa00-ee98-11e9-9cd4-fe2818300f1f.png)
- The figure above shows the model ERD(Entity Relationship Diagram) used as a unit in django.
- Each relation is expressed in table units. Each table is represented in django models

2.View
------
- The figures below describe the UI and function of each button on each view page.
1. **Landing page**

    ![-978cb144-3b24-4577-b586-19803ae3cffb](https://user-images.githubusercontent.com/47180088/66732943-c9d30400-ee98-11e9-9928-7f1ca9d6d2ac.png)

    - First page when user accesses fever time. Users are redirected to this page when they try to use fever time service without having an account
    - Users without an account can go to **Login page**, **SignUp page**, and have a view of **FeverStart page**
    - Top 3 users with highest fever time are shown in main page
2. **LogIn page**

    ![-9733375e-d67b-4c36-984a-7794f882fbe2](https://user-images.githubusercontent.com/47180088/66732944-c9d30400-ee98-11e9-8974-51e8bdd28a9d.png)

    - Can log in to the site and get authority for using our service
    - Can go to **SignUp page** if the user doesn't have an ID
3. **SignUp page**

    ![-9e3353fb-2b74-4901-8a53-e900d6ba8a62](https://user-images.githubusercontent.com/47180088/66732942-c9d30400-ee98-11e9-9b28-535fb1440e6d.png)
    - User can sign up if they don't have an ID.
    - Users need to make an unique ID and Nickname that doesn't match with others.
    - Users can make nicknames to give short expression of themselves to  their friends.
    - Users need to check some agreements in order to sign up.
4. **MyAccount page**

    ![-0b7fd71b-62f8-429d-88ef-b6191558c537](https://user-images.githubusercontent.com/47180088/66732866-8a0c1c80-ee98-11e9-8cf0-6b17817e609a.png)

    - In myaccount page, users can change their nickname or password.
    - Users can't change their ID
    - Users can check whether they will allow others to view their records.
5. **FeverStart page**

    ![Untitled-d7900d0d-4a3c-49d5-beb6-40b7d04fc5c6](https://user-images.githubusercontent.com/47180088/66732940-c93a6d80-ee98-11e9-9783-ca1c6974a404.png)

    - This page is for starting fever time record.
    - Display three inputs of 'Goal Time', 'Category' and 'Tag'. Then press 'Go Fever' button.
    - If the user types goal time and selects category (and add tag) then clicks 'Go fever' button, navigate to the **FeverMode page**.
6. **FeverMode page**

    ![Untitled-3d512280-7495-47f0-9a15-c985efaecf87](https://user-images.githubusercontent.com/47180088/66733259-ea4f8e00-ee99-11e9-884e-655eac168ac2.png)

    - Give the Guide to adjust user's position for 10 seconds before starting fever. Or they can press skip to move on
    - After 10 seconds, the page automatically switches to fevermode.


    ![Untitled-b9380d75-53fa-49ad-94ec-51777d6b6174](https://user-images.githubusercontent.com/47180088/66732939-c93a6d80-ee98-11e9-9794-7dc49fe1e6e5.png)

    - This page records the fever status and proceeds with the guidance.
    - There is a button to turn on/off my live camera screen.
    - There is a button to turn notifications on /off when service detect that I am not focused.
    - In the bottom, updates my captured image to the screen once per minute.
    - In the upper right corner, the progress of the fevermode is shown.
    - If the 'End Fever' button is pressed, exit fever and go to the **FeverEnd page**.
7. **FeverEnd page**

    ![Untitled-73a73f68-75bf-4a04-99a9-094d3a11bcda](https://user-images.githubusercontent.com/47180088/66732938-c8a1d700-ee98-11e9-8bfc-929806831eeb.png)

    - This page shows fever time information when user clicks 'End Fever' button in the **FeverMode page**.
    - Display 'Total time', 'Fever time', and 'Avg Fever rate' from when user clicks 'Go Fever' button to 'End Fever' button.
    - If the user clicks 'Restart Fever' button, navigate to the **FeverStart page**.
8. **MyData page**

    ![Untitled-8cd4f0b2-16a6-4569-9e87-81928555b700](https://user-images.githubusercontent.com/47180088/66732937-c8a1d700-ee98-11e9-8288-3a4de771f7f0.png)

    - This page shows past fever time records.
    - Display cumulative bar graph (x = time unit(day, week ,month), y = time) showing how much time the user was in fever mode and the total time the user was using our detection service
    - Fever time colored in red, additional unconcentrated time colored in black
    - Time unit selecting button (Daily, Weekly, Monthly) exist on top of graph.
    - User can select date from the Calendar.
    - Small Print and save button at the side of graph.
    - Below the graph, shows the percentage of used category by pie graph
    - For Daily mode, you can see history details by log records.
    - If the user clicks those two buttons, he/she can view graph for different time periods.

9. **Friend page**

    ![Friend_page-cbfaa993-33ef-48ac-bd6c-5fdfb103e396](https://user-images.githubusercontent.com/47180088/66732927-c6d81380-ee98-11e9-96fa-f63efe5d432d.png)

    ![Friending_list-45dd501b-7984-4ed1-991e-fcfe2e6ab931](https://user-images.githubusercontent.com/47180088/66732929-c6d81380-ee98-11e9-98fb-c566e056a761.png)

    - This page shows list of groups the user is in, user's friend and friend requests.
    - Group list is shown in the center while information related to friend management is at the right side bar.
    - Group list displays group's name, member count and member's Nickname who is top of the leaderboard.
    - Above group list exist two buttons "Add Group" to make new group and "Add friend" to send invitation to new friend
    - The User can switch from viewing friends to friend invitation by clicking 'Requests'.
    - Friend list shows all friends name and by clicking their badge, the user will be redirected to **FriendData page**.
    - If friend doesn't allow to show data, the badge color becomes gray.
    - In Friend List, beside friend's name there will be delete friend button . By pressing this button the friend will be removed from the user's friend list and also the user will be removed from the friend's friend list.
    - Invitation on Friending list have 2 options. Either to accept or decline by pressing check or x mark respectively.
10. **GroupDetail page**

    ![Group_detail-06a1ceb8-ed96-4967-a0ef-bb4cc301c67c](https://user-images.githubusercontent.com/47180088/66732932-c770aa00-ee98-11e9-9b96-95e07ae512c6.png)

    - Group page displays Fever time Leaderboard and Group comments.
    - Group leaderboard displays rank of each member and shows their weekly fever time.
    - User can click arrow to view past leaderboards
    - User can click group member in leaderboard to navigate to group member's **Data page**
    - Comment shows author nickname and content.
    - Comment author can delete or edit their own comment
    - By typing new comment in new comment section and by pressing send comment is added to comment list.
11. **FriendData page**
    ![Friend_data-b065157a-1031-4a4a-81b2-d37ede6717b5](https://user-images.githubusercontent.com/47180088/66732945-ca6b9a80-ee98-11e9-9cfd-36f3710a1015.png)

    - This page displays friends's fever data.
    - This page is exactly same as **MyData page**.
    - View is not allowed if the user(friend) did not allow show data in **MyAccount page**


3.Controller
-------------

<body><article id="3aeb5377-9669-48cb-ba79-4dfd5141786a" class="page sans"><header><h1 class="page-title">API</h1></header><div class="page-body"><table class="collection-content"><thead><tr><th>API</th><th>GET(가져오기)</th><th>POST(추가)</th><th>PUT(수정)</th><th>DELETE(삭제)</th></tr></thead><tbody><tr id="1fbedced-687b-4d34-a5f7-b76aaf81fff7"><td class="cell-title"><a>api/user</a></td><td class="cell-;J@v">Send (ID, PW)</td><td class="cell-`&#x27;1S">Send Account Data</td><td class="cell-_@!_">Account Edit (NickName, PW)</td><td class="cell-^O{[">Delete account</td></tr><tr id="79ccc2be-00a8-49d1-b0ca-a4dd1841221a"><td class="cell-title"><a>api/friend_request</a></td><td class="cell-;J@v">Send (myID) → get request to ID</td><td class="cell-`&#x27;1S">Send (MyID, Friend_ID)</td><td class="cell-_@!_">X</td><td class="cell-^O{[">Decline Request (Request ID)</td></tr><tr id="00277ecd-5aa8-4d2e-97b5-53705f0c71c7"><td class="cell-title"><a>api/friend_real</a></td><td class="cell-;J@v">Send (myID) → get real friend_list</td><td class="cell-`&#x27;1S">Accept Request (MyID, FriendID)</td><td class="cell-_@!_">X</td><td class="cell-^O{[">Delete Friend (myID,, FID)</td></tr><tr id="17477d97-e266-45b7-9cbb-d50b1ff7aeda"><td class="cell-title"><a>api/group</a></td><td class="cell-;J@v">Send (myID) → get all group name /friend</td><td class="cell-`&#x27;1S">Make new Group</td><td class="cell-_@!_">X</td><td class="cell-^O{[">X</td></tr><tr id="93978bb1-81ac-493e-8cb7-ca568688589a"><td class="cell-title"><a>api/group_member</a></td><td class="cell-;J@v">Send (GID) → get all group member &amp; make leaderboard</td><td class="cell-`&#x27;1S">Invite member</td><td class="cell-_@!_">X</td><td class="cell-^O{[">Get out of Group (if member becomes 0 group is deleted)</td></tr><tr id="9374c314-672d-41be-ba24-99e87b41de5e"><td class="cell-title"><a>api/group_comment</a></td><td class="cell-;J@v">Get all comment from GID</td><td class="cell-`&#x27;1S">Add Comment</td><td class="cell-_@!_">Edit Comment</td><td class="cell-^O{[">Delete comment</td></tr><tr id="d1b891b9-f4a6-4baf-bd55-fd61ac1ca4f3"><td class="cell-title"><a>api/fever_history</a></td><td class="cell-;J@v">Send (UID, D/W/M) Get all history for USER</td><td class="cell-`&#x27;1S">(start fever)Make new history ⇒ response = HID</td><td class="cell-_@!_">End Fever → Average rate</td><td class="cell-^O{[">X</td></tr><tr id="f66832f3-c717-402c-add9-759e60b06607"><td class="cell-title"><a>api/fever_progress</a></td><td class="cell-;J@v">Get fever rate of last 10 min</td><td class="cell-`&#x27;1S">Send Image, End Time ⇒ Fever Y/N</td><td class="cell-_@!_">X</td><td class="cell-^O{[">X</td></tr><tr id="978d8029-f4d3-4b6f-962c-9a410b227689"><td class="cell-title"><a>api/fever_exception</a></td><td class="cell-;J@v">Get HID with End time ==null → time spent</td><td class="cell-`&#x27;1S">X</td><td class="cell-_@!_">X</td><td class="cell-^O{[">X</td></tr><tr id="2925afa8-691e-478f-986e-31dbbbab586c"><td class="cell-title"><a>api/friend_history</a></td><td class="cell-;J@v">Send (myUID,friendUID, D/W/M) Get all history for friend</td><td class="cell-`&#x27;1S">X</td><td class="cell-_@!_">X</td><td class="cell-^O{[">X</td></tr><tr id="338e3908-0e8a-47d8-ba75-88e93bc35440"><td class="cell-title"><a>api/check_friend</a></td><td class="cell-;J@v">Send(myUID, friendUID) return true if friend</td><td class="cell-`&#x27;1S">X</td><td class="cell-_@!_">X</td><td class="cell-^O{[">X</td></tr><tr id="40bf6c3b-1512-4d64-ba7f-d68d7996ca25"><td class="cell-title"><a>api/check_group</a></td><td class="cell-;J@v">Send(myUID, GroupID) return true if in the group</td><td class="cell-`&#x27;1S">X</td><td class="cell-_@!_">X</td><td class="cell-^O{[">X</td></tr></tbody></table></div></article></body>

Design Details
-------------
### Frontend Design
![1-d93238eb-15e2-4f49-8d22-bce7d5fb8194](https://user-images.githubusercontent.com/47180088/66732941-c93a6d80-ee98-11e9-811d-4ac53b9a450d.jpg)
### Frontend Detail
1. **Common Headers**

    **When user is not logged in**

    ---

    - clickGoFever()
        - go to go fever page to get a view of our service
    - clickLogin()
        - go to login page
    - clickSignUp()
        - go to sign up page

    **When user is logged in**

    ---

    - clickGoFeverPage()
        - go to GoFever page
    - clickMyDataPage()
        - go to MyData page
    - clickFriendsPage()
        - go to Friends page
    - clickMyAccountPage()
        - go to MyAccount page
    - clickLogout()
        - user logs out and goes to landing page

2. **Landing page**
    - clickNextImage()
        - see the next preview image
    - clickPreviousImage()
        - see the previous preview image
3. **LogIn page**
    - clickLogin()
        - check user's ID and password and get logged in if they are valid
        - if ID and password is invalid, give an error message

    - clickSignUpPage()
        - go to SignUp page
4. **SignUp page**
    - clickSignUp()
        - check if same ID or Nickname is in user database, and if password is valid by using api/user GET method
        - If any of these inputs fail to be valid, or if any of agreements are not checked, give an error message showing what was wrong
        - If all inputs are valid, add new user to database using api/user POST method. Also, give a message that signup was successfully done.
5. **MyAccount page**
    - clickConfirmChange()
        - check if same Nickname is in user database, and if password is valid by using api/user GET method
        - If any of these inputs fail to be valid,  give an error message showing what was wrong
        - If all inputs are valid, change user's information in the database using api/user PUT method. Also, give a message that user information was successfully modified.
6. **FeverStart page**
    - startFever()
        - Try start fever with given goal time and category.
        - Call api / fever_history on POST
        - Get hid as response and Navigate '/fevermode' + hid page.

7. **FeverMode page**

    - goFevermode()
        - Go to the fevermode page which starts recording after 5 seconds.
    - checkPrevFeverNotEnd()
        - Check if there is a feverhistory that has not been terminated before. Call api / fever_exception on GET using hid.
        - If there is a not-end fevertime, it will be prompted with a pop-up to continue or end it.
    - clickShowCamera()
        - Turn on / off show my current camera screen.
    - clickAlarmOnOff()
        - Turns the alarm display mode on and off when I'm not focused.
    - updateProgressTime()
        - Increases the progress time by 1 second.
    - sendProgressImage()
        - Captures my current screen and updates the image on the page screen. Then send the screenshot to / api / fever_progress on POST.
    - getFeverRate()
        - Call / api / fever_progress on GET. Once every 10 minutes, get the last 10 minutes of fever rate(concentrated rate).
    - clickEndFever()
        - End the current fever. Call /api/fever_history on PUT. Then go to the **FeverEnd page**.
8. **FeverEnd page**
    - clickRestartFever()
        - Move to the **FeverStart page**.
    - getFeverHistory()
        - Call / api / fever_history on GET.
        - Get information of previous fever.
9. **MyData page**
    - getMyData()
        - Call (/api) / fever_history on GET.
        - Get all history of the user.
    - createBarGraph()
        - Draw a bar graph with selected data.
        - Each bar is color coded by category.
    - clickTimeUnit()
        - Change time unit(day, week, month) of the bar graph.
        - Process Mydata according to each time unit for graph.
    - moveLeftInterval()
        - Move the graph to left time interval.
    - moveRightInterval()
        - Move the graph to right time interval.
10. **Friend Bar**
    - getFriendList()
        - get friend list to render
            - Uses /api/friend_real GET : returns friend list of User
    - getFriendingList()
        - get friending list to render
    - viewFriendData()
        - When friend name is clicked then redirect to Friend Data URL page.
    - acceptFriendReq()
        - accept friend request
            - Use api/friend_request DELETE : to Delete handled friend request
            - Use /api/friend_real POST : Add newly accepted friend to friend list
    - declineFriendReq()
        - Decline Friend Request
            - Use api/friend_request DELETE : to Delete handled friend request
    - clickFriendList()
        - Change side bar to render Friend List
    - clickFriendingList()
        - Change sidebar to render Friending List
    - clickDeleteFriend()
        - Display warning popup when delete friend button is clicked
    - sendDeleteFriend()
        - Delete friend when delete is clicked in delete friend warning popup
            - Use /api/friend_real DELETE  : Delete friend from friend list
    - closePopUp()
        - Close popup and re-render page
    - clickAddFriend()
        - Display add friend popup when clicked
        - Popup takes friend ID as input
    - sendFriendReq()
        - When Send request is clicked send friend request
            - Uses api/friend_request POST : add friend request
        - if error code is received display error type in popup

11. **GroupDetail page**

	- checkIsGroup()
	    - checks if the user is in the group by using api/group_check GET. If not, redirect to friends page.
	- getMemberList()
	    - get all members and their records for the leaderboard in the group using api/group_member  GET method
	- getCommentList()
	    - get all comments in the group using api/group_comment GET method
	- clickInviteFriend()
	    - If clicked, a page with checkboxes of all of your friends pop up for the user to select friends they want to invite
	- closePopUp()
	    - If 'Cancel' is clicked, no change is made and popup is closed
	- sendInviteFriend()
	    - if 'Invite Friends' is clicked with some checkboxes selected, selected friends are invited to the group with a success message
	    - To get the user's friends list, api/friend_real GET method is called.
	    - To add group members in the database, api/group_member POST method is called
	- clickExitGroup()
	    - Gives a confirm message whether the user is sure to exit the group.
	- clickExitConfirm()
	    - If user clicks confirm in popup, user exits from group.
	    - api/group_member DELETE method is called to erase user from the database. If there was only one user in the group, the group is erased from the database
	- clickCreateComment()
	    - Comment showing the author, created date, and content is created in the group
	    - api/group_comment POST method is called to create the comment in database.
	- clickDeleteComment(comment)
	    - Comment made by the user is deleted from the page
	    - api/group_comment DELETE method is called to erase comment in database
	- clickEditComment(comment)
	    - Comment made by the user is edited with an edit mark shown beside the comment
	    - api/group_comment PUT method is called to modify the comment in database

12. **FriendData page**

	- checkIsFriend()
	    - check if user is a friend
	    - Uses /api/check_friend GET
	    - if not a friend and logged in redirect to group list page
	- getFriendData()
	    - Call /api/fever_history GET.
	    - Get all history of the friend.
	- createBarGraph()
	    - Draw a bar graph with selected data.
	- clickTimeUnit()
	    - Change time unit(day, week, month) of the bar graph.
	    - Process the history data according to each time unit for graph.
	- moveLeftInterval()
	    - Move the graph to left time interval.
	- moveRightInterval()
	    - Move the graph to right time interval.

13. **Group List**

	- getGroupList()
	    - get group list to render
	        - uses /api/group GET : return group list of user
	- clickAddGroup()
	    - Displays add group popup when "Add group" button is clicked
	    - Popup takes desired group name as input
	- sendMakeGroup()
	    - Make new group when make group in add group popup is clicked
	        - Uses api/group POST : add new Group
	- closePopUp()
	    - If 'Cancel' is clicked, no change is made and popup is closed
	- viewGroupDetail()
	    - Redirect to group detail page when group name is clicked

### Frontend Relations

![Frontend_Relations-dc372d73-61df-43ca-ad9c-7cc80c20aa6c](https://user-images.githubusercontent.com/47180088/66732930-c770aa00-ee98-11e9-87f9-687eb265c386.jpg)

### Backend detail

![Untitled-0c29edd7-010a-40bf-9fe0-02dc763e4171](https://user-images.githubusercontent.com/47180088/66732933-c770aa00-ee98-11e9-9cd4-fe2818300f1f.png)
The following is the ERD of the designed DB. 

One user can have multiple fever_history. A fever_history is created by analyzing the records of multiple fever_progresses.
A user can also make several friends. A user can also belong to multiple groups. In addition, several group members can belong to a group. Several comments can be made in a group.

Implementation Plan
-----------
To be able to show our work as an output, we are going to start from basic components such as Login page, MyAccount page, Signup page, and basic fever time UI. Then we will move on to supplementary features such as friends, and groups. We will get started from sprint 2 and try to make a visible output in sprint 3. 

The most important and most difficult feature, which is recording the user's fever time and making user history would be worked as well in parallel starting from the 2nd sprint.

As we make progress in our project, we will think of other extreme exceptional cases and more specific user stories.

The table below is showing each features, and the major assignee for each feature. Each assignee will be in charge of making the frontend, backend, and test code for each feature.

### Planning board
<body><article id="45609f88-a36d-4a1f-a76a-0f45904c0c60" class="page sans"><div class="page-body"><table class="collection-content"><thead><tr><th></th><th>feature</th><th>Difficulties( easy 1 ~ hard 5)</th><th>Time(Days)</th><th>Sprints</th><th>Assignee</th><th>Challenge</th></tr></thead><tbody><tr id="72dc28e6-a763-428f-9ff9-7218f0f4912c"><td class="cell-title"><a>Landing</a></td><td class="cell-;J@v">display carousell showing our page</td><td class="cell-`&#x27;1S">1</td><td class="cell-_@!_">0.5</td><td class="cell-^O{[">5</td><td class="cell-^~b&lt;">Yoo Youngjae</td><td class="cell-op}&amp;"></td></tr><tr id="e7aa2b71-793f-403e-826e-6314e15f1149"><td class="cell-title"><a >Login</a></td><td class="cell-;J@v">log in to user account</td><td class="cell-`&#x27;1S">2.5</td><td class="cell-_@!_">2</td><td class="cell-^O{[">3</td><td class="cell-^~b&lt;">Chun Inwhan</td><td class="cell-op}&amp;"></td></tr><tr id="0124b8c7-b78d-45b8-9b9c-0244730a1936"><td class="cell-title"><a >Signup</a></td><td class="cell-;J@v">sign up to make an account</td><td class="cell-`&#x27;1S">2</td><td class="cell-_@!_">1</td><td class="cell-^O{[">3</td><td class="cell-^~b&lt;">SeungYul Lee</td><td class="cell-op}&amp;"></td></tr><tr id="c5f8b3f7-37e2-4b2b-8beb-0877b42f356b"><td class="cell-title"><a >MyAccount</a></td><td class="cell-;J@v">enable users to modify their account data</td><td class="cell-`&#x27;1S">2</td><td class="cell-_@!_">1</td><td class="cell-^O{[">3</td><td class="cell-^~b&lt;">SeungYul Lee</td><td class="cell-op}&amp;"></td></tr><tr id="a0b0d143-fd22-4275-a226-6c13f937d5ef"><td class="cell-title"><a >Fever start</a></td><td class="cell-;J@v">preparing page before fever mode</td><td class="cell-`&#x27;1S">2</td><td class="cell-_@!_">1</td><td class="cell-^O{[">3</td><td class="cell-^~b&lt;">Seung Geon Lee</td><td class="cell-op}&amp;"></td></tr><tr id="beba3278-bbf6-431a-af6a-7ce73544ae00"><td class="cell-title"><a >Fever mode</a></td><td class="cell-;J@v">camera screenshot, Photo analysis, fever recording, Using webcam</td><td class="cell-`&#x27;1S">5</td><td class="cell-_@!_">14</td><td class="cell-^O{[">2, 3, 4, 5</td><td class="cell-^~b&lt;">Yoo Youngjae</td><td class="cell-op}&amp;">Photo analysis, ssl</td></tr><tr id="e1a8d8c8-69bd-49aa-9d93-050cc70da09d"><td class="cell-title"><a >Fever end</a></td><td class="cell-;J@v">show previous fevertime record</td><td class="cell-`&#x27;1S">2</td><td class="cell-_@!_">1</td><td class="cell-^O{[">3</td><td class="cell-^~b&lt;">Seung Geon Lee</td><td class="cell-op}&amp;"></td></tr><tr id="3eb5e839-e254-40af-9d87-9c22abc7766f"><td class="cell-title"><a >My data</a></td><td class="cell-;J@v">show my history data as bar graph.</td><td class="cell-`&#x27;1S">4</td><td class="cell-_@!_">5</td><td class="cell-^O{[">4</td><td class="cell-^~b&lt;">Seung Geon Lee</td><td class="cell-op}&amp;"></td></tr><tr id="c8eb5fa1-9c8b-4c1f-80d9-e4e7b58eaf4b"><td class="cell-title"><a >Friends</a></td><td class="cell-;J@v">throw friend requests, show friends, show groups, show friend requests</td><td class="cell-`&#x27;1S">4</td><td class="cell-_@!_">3</td><td class="cell-^O{[">3,4</td><td class="cell-^~b&lt;">Seung Yul Lee</td><td class="cell-op}&amp;"></td></tr><tr id="d8783eee-95be-45a0-ade1-b34a203c570b"><td class="cell-title"><a >Group</a></td><td class="cell-;J@v">show group leaderboard, group comment, group invite friends</td><td class="cell-`&#x27;1S">4</td><td class="cell-_@!_">3</td><td class="cell-^O{[">4</td><td class="cell-^~b&lt;">Chun Inwhan</td><td class="cell-op}&amp;"></td></tr></tbody></table></div></article></body>

Testing Plan
-------
### Unit Testing

Both fronend and backend are split into sublayers to be tested. We will test React using Jest & Enzyme. and will test Django using python unittest module (or pytest).

We set a goal of 90% code coverage.

### Functional Testing

All APIs will be tested. We will test our simple use cases(login, fever, and ticket managements etc.). We will use mocking and stubbing. We will use Kakao Vision API and Microsoft Azure object detection API to analyze concentration rate of users. We will test they really works well on Django and serve well to React. We will also test that all our features work in deployment environment as well as development environment. Both frontend and backend will be tested using Jest and Enzyme, python unittest module(or pytest).


### Acceptance & Integration Testing

We will use Travis CI for automatic continuous integration test.
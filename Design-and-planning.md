Change history
-------
Rev. 1.0.0 2019-10-14 - initial version
<br>
Rev. 1.1.0 2019-12-06 - final version

System Architecture
--------
![Untitled-7a0c4241-10ec-4b64-95f0-84dc20f3b852](https://user-images.githubusercontent.com/8779296/70844601-1205a700-1e87-11ea-8de7-c06b35d31f85.png)
- When the client connects to our url, they see the view implemented by react.
- In each page, the component request the necessary data through api using http request. At this time, axios library is used.
- When api is requested, logic codes written in model units are executed in django. The necessary storage data is called by accessing the database using mysql.

Model
---------
![Untitled-0c29edd7-010a-40bf-9fe0-02dc763e4171](https://user-images.githubusercontent.com/47180088/66732933-c770aa00-ee98-11e9-9cd4-fe2818300f1f.png)
- The figure above shows the model ERD(Entity Relationship Diagram) used as a unit in django.
- Each relation is expressed in table units. Each table is represented in django models

View
------
- The figures below describe the UI and function of each button on each view page.
1. **Landing page**

    ![-978cb144-3b24-4577-b586-19803ae3cffb](https://user-images.githubusercontent.com/8779296/70844629-5abd6000-1e87-11ea-8036-28be7a69d69e.png)

    - First page when user accesses fever time. Users are redirected to this page when they try to use fever time service without having an account
    - Users without an account can go to **Login page**, **SignUp page**, and have a view of **FeverStart page**
    - Top 3 users with highest fever time are shown in main page
2. **LogIn page**

    ![-9733375e-d67b-4c36-984a-7794f882fbe2](https://user-images.githubusercontent.com/8779296/70844635-64df5e80-1e87-11ea-85b4-0020ad7c1b08.png)

    - Can log in to the site and get authority for using our service
    - Can go to **SignUp page** if the user doesn't have an ID
3. **SignUp page**

    ![image](https://user-images.githubusercontent.com/8779296/70844703-0ff01800-1e88-11ea-9526-0d632f89d528.png)
    - User can sign up if they don't have an ID.
    - Users need to make an unique ID and Nickname that doesn't match with others.
    - Users can make nicknames to give short expression of themselves to  their friends.
    - Users need to check some agreements in order to sign up.
4. **MyAccount page**

    ![-0b7fd71b-62f8-429d-88ef-b6191558c537](https://user-images.githubusercontent.com/8779296/70844702-0f578180-1e88-11ea-93df-fcf3792925f3.png)

    - In myaccount page, users can change their nickname or password.
    - Users can't change their ID
    - Users can check whether they will allow others to view their records.
5. **FeverStart page**

    ![Untitled-d7900d0d-4a3c-49d5-beb6-40b7d04fc5c6](https://user-images.githubusercontent.com/8779296/70844701-0f578180-1e88-11ea-9992-c0b221acef00.png)

    - This page is for starting fever time record.
    - Display three inputs of 'Goal Time', 'Category' and 'Tag'. Then press 'Go Fever' button.
    - If the user types goal time and selects category (and add tag) then clicks 'Go fever' button, navigate to the **FeverMode page**.
    - Tag is optional.
6. **FeverMode page**

    ![fevermode](https://user-images.githubusercontent.com/8779296/70844699-0f578180-1e88-11ea-9cb7-cb651d805bef.png)

    - Give the Guide to adjust user's position for 10 seconds before starting fever. Or they can press skip to move on
    - After 10 seconds, the page automatically switches to fevermode.


    ![fevermode2](https://user-images.githubusercontent.com/8779296/70844697-0f578180-1e88-11ea-867b-872f925cfb38.png)

    - This page records the fever status and proceeds with the guidance.
    - There is a button to turn on/off my live camera screen.
    - There is a button to turn on/off the hide mode. If hide mode  turn on, the time will be shown only.
    - There is a button to turn notifications on /off when service detect that I am not focused.
    - In the bottom, updates my captured image to the screen once per minute.
    - In the upper right corner, the progress of the fevermode is shown.
    - If the 'End Fever' button is pressed, exit fever and go to the **FeverEnd page**.
7. **FeverEnd page**

    ![feverend](https://user-images.githubusercontent.com/8779296/70844695-0ebeeb00-1e88-11ea-9034-bac9b2cf6739.png)

    - This page shows fever time information when user clicks 'End Fever' button in the **FeverMode page**.
    - Display 'Total time', 'Fever time', and 'Avg Fever rate' from when user clicks 'Go Fever' button to 'End Fever' button.
    - If the user clicks 'Restart Fever' button, navigate to the **FeverStart page**.
8. **MyData page**
    ![mydata1](https://user-images.githubusercontent.com/8779296/70844694-0ebeeb00-1e88-11ea-917e-f9f43f4a0310.png)
    ![mydata2](https://user-images.githubusercontent.com/8779296/70844693-0ebeeb00-1e88-11ea-8c16-327b5704fc2f.png)
    ![mydata3](https://user-images.githubusercontent.com/8779296/70844692-0e265480-1e88-11ea-9203-579f7b5c74a0.png)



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

    ![friend](https://user-images.githubusercontent.com/8779296/70844691-0e265480-1e88-11ea-88b6-a4444bab0485.png)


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

    ![leaderboard](https://user-images.githubusercontent.com/8779296/70844690-0d8dbe00-1e88-11ea-80c5-d63be6ce863c.png)

    - Group page displays Fever time Leaderboard and Group comments.
    - Group leaderboard displays rank of each member and shows their weekly fever time.
    - User can click arrow to view past leaderboards
    - User can select tag to specify tag that user wants to view in leaderboard
    - User can click group member in leaderboard to navigate to group member's **Data page**  
    - Comment shows author nickname and content.
    - Comment author can delete or edit their own comment
    - By typing new comment in new comment section and by pressing send comment is added to comment list.
10. **FriendData page**

    ![frienddata](https://user-images.githubusercontent.com/8779296/70844689-0d8dbe00-1e88-11ea-8ca7-d32b4e9f3cda.png)


    - This page displays friends's past fever data.
    - This page is exactly same as MyData page.
    - Checks if viewer is authorized to see data

Controller
-------------

<body><article id="614dabf2-727d-4065-bdca-a0854f4229aa" class="page sans"><header><h1 class="page-title">apis</h1><table class="properties"><tbody><tr class="property-row property-row-select"><th>Status</th><td></td></tr></tbody></table></header><div class="page-body"><p id="b0d692b1-846e-43aa-b28b-bfdf51d8e60a" class="">
</p><div id="a9c13e59-7b88-42a8-bb27-fca3bfd8abdc" class="collection-content"><h4 class="collection-title">API</h4><table class="collection-content"><thead><tr><th>API</th><th>GET(가져오기)</th><th>POST(추가)</th><th>PUT(수정)</th><th>DELETE(삭제)</th></tr></thead><tbody><tr id="9a7a5a19-e0fa-4159-8107-be98d4e8f408"><td class="cell-title"><a href="https://www.notion.so/api-user-9a7a5a19e0fa41598107be98d4e8f408">api/user</a></td><td class="cell-;J@v">get user info</td><td class="cell-`&#x27;1S">X</td><td class="cell-_@!_">Edit user nickname and password</td><td class="cell-^O{[">X</td></tr><tr id="519fdd4f-4bf9-4c48-a45e-b749e497f4cf"><td class="cell-title"><a href="https://www.notion.so/api-user-signin-519fdd4f4bf94c48a45eb749e497f4cf">api/user/signin/</a></td><td class="cell-;J@v">X</td><td class="cell-`&#x27;1S">Login user</td><td class="cell-_@!_">X</td><td class="cell-^O{[">X</td></tr><tr id="1702cbda-304f-46af-8160-e0db5f770160"><td class="cell-title"><a href="https://www.notion.so/api-user-signout-1702cbda304f46af8160e0db5f770160">api/user/signout/</a></td><td class="cell-;J@v">Logout user</td><td class="cell-`&#x27;1S">X</td><td class="cell-_@!_">X</td><td class="cell-^O{[">X</td></tr><tr id="893c7567-3a6e-4505-be0e-f2ff5fb81230"><td class="cell-title"><a href="https://www.notion.so/api-user-signup-893c75673a6e4505be0ef2ff5fb81230">api/user/signup/</a></td><td class="cell-;J@v">X</td><td class="cell-`&#x27;1S">Signup user</td><td class="cell-_@!_">X</td><td class="cell-^O{[">X</td></tr><tr id="038cd782-dac5-49c2-8e10-48ba2f3de7eb"><td class="cell-title"><a href="https://www.notion.so/api-user-social-038cd782dac549c28e1048ba2f3de7eb">api/user/social/</a></td><td class="cell-;J@v">X</td><td class="cell-`&#x27;1S">X</td><td class="cell-_@!_">Change user showdata status</td><td class="cell-^O{[">X</td></tr><tr id="ec5e0ee7-927c-4c14-95a4-cf63afc49236"><td class="cell-title"><a href="https://www.notion.so/api-user-social-int-user_id-ec5e0ee7927c4c1495a4cf63afc49236">api/user/social/&lt;int:user_id&gt;/</a></td><td class="cell-;J@v">Check if user is authorized to view data</td><td class="cell-`&#x27;1S">X</td><td class="cell-_@!_">X</td><td class="cell-^O{[">X</td></tr><tr id="bae46d5a-911c-472c-9d71-9118827fe82e"><td class="cell-title"><a href="https://www.notion.so/api-user-token-bae46d5a911c472c9d719118827fe82e">api/user/token</a></td><td class="cell-;J@v">Get token when first accessing service</td><td class="cell-`&#x27;1S">X</td><td class="cell-_@!_">X</td><td class="cell-^O{[">X</td></tr><tr id="1ffeebe6-bf8a-42d0-b1cd-868843b27567"><td class="cell-title"><a href="https://www.notion.so/api-friend-request-1ffeebe6bf8a42d0b1cd868843b27567">api/friend/request/</a></td><td class="cell-;J@v">Get user&#x27;s request list</td><td class="cell-`&#x27;1S">Send request to other user</td><td class="cell-_@!_"></td><td class="cell-^O{["></td></tr><tr id="dd55edd6-c488-4abe-9e8a-016136f1f913"><td class="cell-title"><a href="https://www.notion.so/api-friend-request-str-to_nickname-dd55edd6c4884abe9e8a016136f1f913">api/friend/request/&lt;str:to_nickname&gt;/</a></td><td class="cell-;J@v"></td><td class="cell-`&#x27;1S"></td><td class="cell-_@!_"></td><td class="cell-^O{[">Refuse request</td></tr><tr id="9783b60a-b113-436b-a082-278a60a83f91"><td class="cell-title"><a href="https://www.notion.so/api-friend-real-9783b60ab113436ba082278a60a83f91">api/friend/real/</a></td><td class="cell-;J@v">Get user&#x27;s friend list</td><td class="cell-`&#x27;1S">Accept other&#x27;s request</td><td class="cell-_@!_"></td><td class="cell-^O{["></td></tr><tr id="d8e9c7f5-f554-4a5c-9433-f1339a2cdeaa"><td class="cell-title"><a href="https://www.notion.so/api-friend-real-str-nickname-d8e9c7f5f5544a5c9433f1339a2cdeaa">api/friend/real/&lt;str:nickname&gt;/</a></td><td class="cell-;J@v"></td><td class="cell-`&#x27;1S"></td><td class="cell-_@!_"></td><td class="cell-^O{[">Delete friend</td></tr><tr id="e0982a12-f24d-4145-b6a5-c2b8aaad2f92"><td class="cell-title"><a href="https://www.notion.so/api-group-e0982a12f24d4145b6a5c2b8aaad2f92">api/group/</a></td><td class="cell-;J@v">get all group user is in</td><td class="cell-`&#x27;1S">Make new Group</td><td class="cell-_@!_">X</td><td class="cell-^O{[">X</td></tr><tr id="98c8c651-d28f-4232-9f3e-e0580d474543"><td class="cell-title"><a href="https://www.notion.so/api-group-group_member-int-group_id-98c8c651d28f42329f3ee0580d474543">api/group/group_member/&lt;int:group_id&gt;/</a></td><td class="cell-;J@v">X</td><td class="cell-`&#x27;1S">Invite member</td><td class="cell-_@!_">X</td><td class="cell-^O{[">Exit Group (if member becomes 0 group is deleted)</td></tr><tr id="541f3fad-5494-4ae3-9ee6-399841e93082"><td class="cell-title"><a href="https://www.notion.so/api-group-group_add-int-group_id-541f3fad54944ae39ee6399841e93082">api/group/group_add/&lt;int:group_id&gt;/</a></td><td class="cell-;J@v">get list of friends not in the group</td><td class="cell-`&#x27;1S">X</td><td class="cell-_@!_">X</td><td class="cell-^O{[">X</td></tr><tr id="7adc835a-3f05-43db-851a-88db8ae0e426"><td class="cell-title"><a href="https://www.notion.so/api-group-leaderboard-int-group_id-int-week_delta-str-fever_tag-7adc835a3f0543db851a88db8ae0e426">api/group/leaderboard/&lt;int:group_id&gt;/&lt;int:week_delta&gt;/&lt;str:fever_tag&gt;/</a></td><td class="cell-;J@v">get fevertime data of a group at week_delta before current week with fever_tag</td><td class="cell-`&#x27;1S">X</td><td class="cell-_@!_">X</td><td class="cell-^O{[">X</td></tr><tr id="a97ecf3a-b714-4307-a368-bab2a89f3cd6"><td class="cell-title"><a href="https://www.notion.so/api-group-social-int-group_id-a97ecf3ab7144307a368bab2a89f3cd6">api/group/social/&lt;int:group_id&gt;/</a></td><td class="cell-;J@v">Check if user is in the group</td><td class="cell-`&#x27;1S">X</td><td class="cell-_@!_">X</td><td class="cell-^O{[">X</td></tr><tr id="f944fbbb-6833-435a-a783-cb8cbc73eaf1"><td class="cell-title"><a href="https://www.notion.so/api-comment-int-group_id-f944fbbb6833435aa783cb8cbc73eaf1">api/comment/&lt;int:group_id&gt;</a></td><td class="cell-;J@v">Get all comment from GID</td><td class="cell-`&#x27;1S">Add Comment</td><td class="cell-_@!_">Edit Comment</td><td class="cell-^O{[">X</td></tr><tr id="d5ae2bfd-0fb6-4be7-9d52-4e496635270d"><td class="cell-title"><a href="https://www.notion.so/api-comment-delete-int-comment_id-d5ae2bfd0fb64be79d524e496635270d">api/comment/delete/&lt;int:comment_id&gt;</a></td><td class="cell-;J@v">X</td><td class="cell-`&#x27;1S">X</td><td class="cell-_@!_">X</td><td class="cell-^O{[">Delete comment with id</td></tr><tr id="703417dc-3886-40b7-9a34-dcaba6b00168"><td class="cell-title"><a href="https://www.notion.so/api-check_friend-703417dc388640b79a34dcaba6b00168">api/check_friend</a></td><td class="cell-;J@v">Send(myUID, friendUID) return true if friend</td><td class="cell-`&#x27;1S">X</td><td class="cell-_@!_">X</td><td class="cell-^O{[">X</td></tr><tr id="d2dfec8f-cfb6-4bb7-8256-653ea7b8bd8e"><td class="cell-title"><a href="https://www.notion.so/api-fever_history-d2dfec8fcfb64bb78256653ea7b8bd8e">api/fever_history</a></td><td class="cell-;J@v">X</td><td class="cell-`&#x27;1S">(start fever)Make new history ⇒ response = HID</td><td class="cell-_@!_">End Fever → Average rate</td><td class="cell-^O{[">X</td></tr><tr id="357c429c-a974-40a6-968c-dd071eaf602c"><td class="cell-title"><a href="https://www.notion.so/api-fever_progress-357c429ca97440a6968cdd071eaf602c">api/fever_progress</a></td><td class="cell-;J@v">X</td><td class="cell-`&#x27;1S">Send Image, End Time ⇒ Fever Y/N</td><td class="cell-_@!_">X</td><td class="cell-^O{[">X</td></tr><tr id="21de5f48-8022-4f02-9ca1-d6a3c2b7e85d"><td class="cell-title"><a href="https://www.notion.so/api-fever_exception-21de5f4880224f029ca1d6a3c2b7e85d">api/fever_exception</a></td><td class="cell-;J@v">Get last unclosed fever history id.</td><td class="cell-`&#x27;1S">X</td><td class="cell-_@!_">close the unclosed fever histories</td><td class="cell-^O{[">X</td></tr><tr id="7a2c7b8a-5846-4fac-846f-3475bb39245a"><td class="cell-title"><a href="https://www.notion.so/api-fever_top_list-7a2c7b8a58464fac846f3475bb39245a">api/fever_top_list</a></td><td class="cell-;J@v">Get top3 fever list of this weeks.</td><td class="cell-`&#x27;1S">X</td><td class="cell-_@!_">X</td><td class="cell-^O{[">X</td></tr><tr id="200f898d-89d9-416f-ae6f-07d1c9cb5380"><td class="cell-title"><a href="https://www.notion.so/api-fever_date_D-200f898d89d9416fae6f07d1c9cb5380">api/fever_date_D</a></td><td class="cell-;J@v">X</td><td class="cell-`&#x27;1S">Send user_id, selectDate and selectCateg → get data for chart.(daily)</td><td class="cell-_@!_">X</td><td class="cell-^O{[">X</td></tr><tr id="976f57cc-45aa-46c1-b235-d48cb136f2c0"><td class="cell-title"><a href="https://www.notion.so/api-fever_date_W-976f57cc45aa46c1b235d48cb136f2c0">api/fever_date_W</a></td><td class="cell-;J@v">X</td><td class="cell-`&#x27;1S">Send user_id, selectDate and selectCateg → get data for chart.(weekly)</td><td class="cell-_@!_">X</td><td class="cell-^O{[">X</td></tr><tr id="544264c1-e758-4553-ab01-8c3409d7d7d3"><td class="cell-title"><a href="https://www.notion.so/api-fever_date_M-544264c1e7584553ab018c3409d7d7d3">api/fever_date_M</a></td><td class="cell-;J@v">X</td><td class="cell-`&#x27;1S">Send user_id, selectDate and selectCateg → get data for chart.(monthly)</td><td class="cell-_@!_">X</td><td class="cell-^O{[">X</td></tr></tbody></table></div><p id="5c61dbf7-b03e-4dfe-8318-ccaeebdee947" class="">
</p></div></article></body>

Design Details
-------------
### Frontend Design
![Frontend_components](https://user-images.githubusercontent.com/8779296/70844686-0d8dbe00-1e88-11ea-8d89-2d9099cca847.jpg)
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
    - getTop3()
        - call GET /api/fever_top_list/ api.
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
    - clicktoggle()
        - call PUT /api/user/social/ to change whether the user will show data
6. **FeverStart page**
    - changeGoalTime(value)
        - Set state given goal time.
    - changeEtcCategory(value)
        - Set state given EtcCategory(tag).
    - changeCategory(value)
        - Set state given Category.
    - onAlarmMessage(message)
        - Show alarm message with given message.
    - clickAlarmClose()
        - Close alarm message window.
    - startFever()
        - Try start fever with given goal time and category.
        - Get hid as response and Navigate '/fevermode' + hid page.

7. **FeverMode page**

    - clickSkip()
        - Go to the fevermode page which starts recording after 10 seconds.
    - checkPrevFeverNotEnd()
        - Check if there is a feverhistory that has not been terminated before. Call api / fever_exception on GET using hid.
        - If there is a not-end fevertime, it will be prompted with a pop-up to continue or end it.
    - onCheckDisplay()
        - Turn on / off hide mode screen.
    - clickDisplayModeEnd()
        - Turn off hide mode screen.
    - onCheckAlarm()
        - Turns the alarm display mode on and off when I'm not focused.
    - clickClose()
        - Close the alarm mode popup.
    - clickConfirm()
        - Turns the alarm mode on.
    - clickShowCamera()
        - Turn on / off show my current camera screen.
    - clickEnd()
        - End the current fever. Call /api/fever_history on PUT. Then go to the **FeverEnd page**.
    - capture()
        - Captures my current screen and updates the image on the page screen. Then send the screenshot to /api/fever_progress on POST.
8. **FeverEnd page**
    - NONE
9. **MyData page**
    - categFunc(selectCateg)
        - convert selected category from 0~3 to string
    - getMyData()
        - Call each function matched with D/W/M
        - If the user don't have authorization, go back to the previous page.
    - getFeverData_D/W/M
        - Call api / fever_data_D/W/M on POST using user_id, selectDate and selectCategory.
        - get Data for the graph and the information.
    - onChangeCalendar(selectDate)
        - Set state with the selectDate from calendar.
    - clickDaily(), clickWeekly(), clickMonthly()
        - Set state with the selected mode(D/W/M)
        - And then, call getFeverData()
    - clickAll(), clickStudy(), clickWork(), clickRead(), clickEtc()
        - Set state with the selected category
        - And then, call getFeverData()
10. **Friend Bar**
    - onGetFriendList()
        - get friend list to render
            - Uses /api/friend/request GET, /api/friend/real/ GET : returns friend and request list of User
    - clickMyFriends()
        - Show friend list
    - clickFriendlingList()
        - Show request list
    - clickAcceptRequest()
        - accept friend request
            - Use /api/friend/real POST : Add newly accepted friend to friend list
    - clickDeclineRequest()
        - Decline Friend Request
            - Use api/friend/request/<str:to_nickname> DELETE : Delete handled friend request
    - clickAddFriend()
        - Show popup to insert friend nickname to send request
    - clickDeleteReal()
        - Show popup to confirm deleting a friend
            - Use /api/friend/real/<str:nickname> DELETE: Delete real friend
    - clickFriend()
        - Go to friend's mydata page to check friend's history
11. **GroupDetail page**
    - checkinfo()
        - checks if the user is in the group by using api/group/social/<int:group_id>/ GET. If not, redirect to Group list page.
    - getLeaderboard()
        - get total weekly fevertime info of all group member for leaderboard using api/group/leaderboard/<int:group_id>/<int:week_delta>/<str:fever_tag>/ GET method
    - clickInviteFriend()
        - If clicked, a page with checkboxes of all of your friends pop up for the user to select friends they want to invite
        - To get the user's friend not in group api/group/group_add/<int:group_id> GET method is called.
    - clickClose()
        - If 'Cancel' is clicked, no change is made and popup is closed. It reset all state to initial state.
    - sendInviteFriend()
        - if 'Invite Friends' is clicked with some checkboxes selected, selected friends are invited to the group with a success message
        - To add group members in the database, api/group/group_members/<int:group_id>/ POST method is called
    - clickExitGroup()
        - Gives a confirm message whether the user is sure to exit the group.
    - clickExitConfirm()
        - If user clicks confirm in popup, user exits from group.
        - api/group/group_members/<int:group_id>/ DELETE method is called to erase user from the database. If 
there this user was last in the group, the group is erased from the database
    - clickfriendName(name)
        - When Friend is check during adding new member, name of friend is added to a List
        - When Clicked again it removes the name from the list
    - clickPrevMonth()
        - week_delta += 4 and refresh leaderboard using getLeaderboard()
    - clickPostMonth()
        - week_delta -= 4 and refresh leaderboard using getLeaderboard()
        - if week_delta < 0 it is set to 0.
    - clickPrevWeek()
        - week_delta += 1 and refresh leaderboard using getLeaderboard()
    - clickPostWeek()
        - week_delta -= 1 and refresh leaderboard using getLeaderboard()
        - if week_delta < 0 it is set to 0.
    - tagSearch()
        - refresh leaderboard with current tag using getLeaderboard()
        - if empty it sends "All" tag

12. **Friends page**

	- onGetGroupList()
	    - Uses /api/group/ GET : Get groups user is joined in
	- clickAddGroup()
	    - Show popup for user to create a group.
            - Uses /api/group/ POST: Create a new group
	- goGroup()
	    - Goes to group detail page of specific group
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

14. **Commnet Section**
    - getCommentList()
        - get all comments in the group using api/comment/<int:group_id>/ GET method
    - clickClose()
        - Close all popup and reset the state to initial value
    - clickCreateComment()
        - Comment with author, created date, and content is created
        - api/comment/<int:group_id>/ POST method is called to create the comment in database.
    - clickDeleteComment(comment_id)
        - comment deletion warning popup is shown when clicked
        - ID of clicked comment is added to the state
    - confirmDeleteComment()
        - In Comment deletion popup if confirm is clicked it delete the comment from the database
        - uses /api/comment/delete/<int:comment_id>/ delete
    - clickEditComment(comment_id)
        - Opens up edit comment popup when an edit mark shown beside the comment is clicked
        - it stores comment id of selected comment and content of it
    - confirmEditComment()
        - Edit the content of selected comment and save the change in database
        - uses  api/comment/<int:group_id>/ PUT
    - CommentOwner(author_name)
        - check if user is comment owner
    - Commentdisable()
        - Check if comment is empty. if empty disable comment post button
### Frontend Relations

![frontend_navigation](https://user-images.githubusercontent.com/8779296/70844685-0cf52780-1e88-11ea-8b12-395cd6056a80.jpg)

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

### Load Testing
We will test load testing of django APIs using  Locust load management tool.
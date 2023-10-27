# ***Design Prototype***

![](https://github.com/UQdeco3500/MR44/blob/main/Trade%20Show/MR44_4dDesignPrototype.pdf)

# ***Poster***

![](https://github.com/UQdeco3500/MR44/blob/main/Trade%20Show/MR44_Poster.png)

***
# ***Prototype***

![](https://github.com/UQdeco3500/MR44/blob/main/prototype/Prototype%20HTML.png)

* **Website**: https://uqdeco3500.github.io/MR44/Stand-up%20Two/MR44/index.html

* **Instructions**
  - Login(https://uqdeco3500.github.io/MR44/Stand-up%20Two/MR44/login.html)
    - Credentials (Student number:_**s1234567**_ Password:_**123456**_)

  - Sports Selection (https://uqdeco3500.github.io/MR44/Stand-up%20Two/MR44/sports.html)
    - Click the image of your favourite sport.

  - Venue Selection (https://uqdeco3500.github.io/MR44/Stand-up%20Two/MR44/venue.html)
    - Click your favourite venue on the table.

  - I Am Here! (https://uqdeco3500.github.io/MR44/Stand-up%20Two/MR44/I_am_here.html)
    - Click [I AM HERE!] to let the system get your real-time location.
    - Click [RESERVE] to reserve a space.
    - Click [SHARE] to share the venue with your friend.
    - Click users in the table to see their profiles.

  - Join (https://uqdeco3500.github.io/MR44/Stand-up%20Two/MR44/join.html)
    - Click [JOIN] to join the team and see the strangers.
    - Click [SHARE] to share the venue with your friend.
    - Click users in the table to see their profiles.

  - Exit (https://uqdeco3500.github.io/MR44/Stand-up%20Two/MR44/exit.html)
    - Click [EXIT] to exit the venue and jump to the feedback page.
    - Click [SHARE] to share the venue with your friend.
    - Click users in the table to see their profiles.

  - Feedback (https://uqdeco3500.github.io/MR44/Stand-up%20Two/MR44/evaluations.html)
    - Click [Submit] to submit your experience.

  - Profile of Myself (https://uqdeco3500.github.io/MR44/Stand-up%20Two/MR44/user_profile2.html)
    - Click [Profile] to change the nickname.
    - Click the avatar in the friend list to chat with your friend.

  - Profile of Other Users (https://uqdeco3500.github.io/MR44/Stand-up%20Two/MR44/user_profile3.html & https://uqdeco3500.github.io/MR44/Stand-up%20Two/MR44/user_profile.html)
    - Click [Profile] to change the nickname.
    - Click the avatar in the friend list to see others' profiles.

  - Reservation (https://uqdeco3500.github.io/MR44/Stand-up%20Two/MR44/appointment.html)
    - Click event to cancel your reservation.

  - Blog (https://uqdeco3500.github.io/MR44/Stand-up%20Two/MR44/blog.html)
    - See some news here.

  - Privacy Policy (https://uqdeco3500.github.io/MR44/Stand-up%20Two/MR44/privacy.html)
    - See our privacy policy here.

  - Chat (https://uqdeco3500.github.io/MR44/Stand-up%20Two/MR44/chat_1_1.html)
    - Reply [good] or [bad] or [table tennis] with Allen, then he will talk to you. Click img to join Allen!

***
# ***Summary***
* **Problem/Opportunity Space**     
  Design a website to help students quickly book multi-player sports appointments while also allowing them to share and view feedback on the sports venue.
* **Solution**   
  Chat & Share & Feedback & Booking  
  Users can _**converse**_ and _**interact**_ with each other through Chat, Share, Feedback and Booking, invite friends to join them based on their _**presence**_ for a workout and rate their partners and venues after the workout for other users to refer to.

  Location  
  _**Activity traces**_ can be used to locate and share with other users to let them know who is exercising there, as well as identify the user's location through the _**location-aware**_ feature, which allows the user to see what strangers are in the vicinity of the venue once they arrive, protecting the _**privacy**_ of all users.


***
# ***Process***

![](https://github.com/UQdeco3500/MR44/blob/main/Trade%20Show/Process.png)<br>Initially, we are targeting users who are eager to find exercise partners characterised by a love of group exercise and dedicated exercise time. The main goal of our app is to simplify the organisation of multi-person sports and encourage broader participation. It works with stadium providers to display available venues and related information. Users can view other people's involvement, invite each other and share costs within the app. Discounts are available for users who participate more and use the venue longer. To ensure genuine participation, the app verifies users' presence and activity by requiring them to sign in at the venue and wear a motion-recognition device. Not only does this approach help users find like-minded sports partners and reduce costs, but it also benefits venue providers by offering discounts to attract users at less busy times, thereby increasing venue utilisation and profitability.<br>


In week 8 of the studio, we got some great advice from Tutor Rosti. First of all, our target group is too vague and broad, which is not favourable for us to do user surveys and research. Secondly, the feature of getting coupons and top-ups will make the user movement not pure, which will happen to be problematic. For example, they are more inclined to get coupons than to participate in multi-player campaigns.<br>


After thoughtful discussion and research within our team, we have iteratively upgraded our product. Our domain/problem space remains unchanged. We have named our product ‘UQ SPORT Finder’, which acts as a supplementary social sports app for UQ sports. We have refined our intended audience to UQ students who wish to book multi-player sports events and provide venue feedback. This refinement makes our user research and evaluation more specific and comprehensive. Additionally, we have decided to eliminate features such as recharge and discount coupons, transitioning towards a free implementation of in-school sports venue reservations.<br>

Since week 9, we have been working on implementing our high-fidelity model into a website, utilising SCSS. We have meticulously divided the work within our group. To ensure that users are genuine UQ students, logging into our app using a school account is mandatory. This aspect involves account security, necessitating collaboration with official entities, so we created a mock-up using a fake account for modelling purposes. We also contemplated ways to motivate students to exercise more and, as a result, designed an interactive friend chat feature. Users can extend exercise invitations via the chat interface, fostering a sense of motivation and encouragement among peers. Concurrently, we devised an interface allowing users to rate the sports venues, facilitating the collection of students' feedback and suggestions for venue improvements. We are confident that students will be proactive in providing valuable insights. Crucially, to ensure that every user acknowledges our privacy policy, we incorporated a checkbox on the login screen. Users must tick this box to confirm that they have read and understood our privacy policy before logging in.<br>

## **Limitation**  

The limitation of our design is that not all students will join the sport through our website, so the real-time number of people in the venues shown on the website may be incorrect. To solve this problem, it might be possible for users who have already arrived at the venues to submit to the system the real number of people participating in the sport, so that it can be updated in real time. In the meantime, as we don't really have a connection with the school venues, the data in the software is not directly extracted from the database, only simulated.

***
# ***Team Collaboration***
| name | contribution |
| :----: | :----: |
| Xianwei Lu (UQvegetable) | • Sports, Venue Selection, Joining, etc. in Figma v1.0 & v2.0<br>• Sports, venue selection, join, exit, location, chat, etc. in HTML v1.0<br>• Wiki maintance|
| Jinfeng Li (pilotLL) | • Project demonstrations and presentations<br>• Partial user interviews<br>• Friends List, User Profile, Chat box in Figma v2.0, Page maintenance in HTML|
| Haoliang Zhang (ZHLeon0404) |• Low Prototype<br>• Chat prototype in Figma<br>• Realization of mobile rendering website <br>• Functionality improvement of the login screen |
| Zhenyu Wang (ZWang47140170) | • blog, contact, evaluations, index, privacy, login (frame and layout) pages and navibar<br>• Continuous page layout optimisation based on user experience |
| Zihao Wang (VictorZihaoWang) |•Project proposal ppt production<br>• The prototype design of the registration interface and recharge interface is in figma <br> • HTML, CSS for user profile interface <br> • Create illustrations for websites, Design posters and flyer, video clips |



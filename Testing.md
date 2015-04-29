In order to ensure that this project works efficiently and correctly for its intended target,
there will be several techniques used to make sure the system is functioning properly

1. TestingThere
will be two types of testing involved with this project: Performance
testing and Alpha testing. Regarding performance testing, the project will be tested for
capacity to handle multiple users. However, since the app is not connected to a
central database at the current time, this testing will be conducted once a central data
server has been set up. During this testing, multiple users will enter input into the text
fields. Once they click the Submit button, the app will be tested in order to see how it
can handle multiple requests. The aspects of the project that will be tested are the text
fields for proper input and the Submit button to ensure that visitor information will be
stored in the SQLite database. Another part of the project that will be tested is the
validation implementation. If the email fields does not contain the @ symbol or
.com/.edu, a message will be displayed to the user stating an invalid email. Similarly,
if the Phone Number is not exactly 10 digits, a error message will be displayed to the
user While there are no proven tools that will be used for this testing, users will be
utilized to simulate a situation in which the app will need to sign people in. Once these
simple functions are proven to work, the project will be released for the first test cases.

2. Error/defect collection and analysisBefore
a system is tested by a user, the chances
are that it will not run correctly since it is the first time that all the code is working
together. This is the time that searches should be performed to uncover what errors
exist within the system. It is important to find errors early within the development
process so that they can be easily fixed. If an error or bug is still present during the
later stages of development, even a simple one can cause a chain of events that can
potentially cripple a system. As stated above, errors that plague the system should be
uncovered and fixed during the early stages of the system. Once these errors have
been fixed, the project can be released for user testing. The functionalities that will be
tested for errors will be the Submit button. If all text fields are not submitted, the error
handling should return a message that all fields need to be filled in. Another
functionality that will be tested will be the faculty button password to access the faculty
page. If the incorrect password has been submitted, an incorrect password message
will be shown to the screen.

In order to see how a system functions, there are several debugging and testing tools
available for developers to use. The android platform itself provides many different options for
testing and debugging apps. Android has a debugger tool called JDWP debugger that will
allow you to debug your application in a VM in order to avoid the hassles of setting up ports.
Another debugging tool provided by android is called Traceview. Traceview helps track the
performance of the application by tracking the time of a method calls, which can help to
improve runtime. There are also many other testing and debugging tools offered by android
to make the process easier and less time consuming for developers. One important testing
method will be to have multiple users using the app at the same time to see if the system can
handle the load as well as see if it responds to multiple user commands. The tool that will
most extensively be used will be the adb shell. The adb shell will allow android studio to
communicate with the device and allow debugging options in areas where the code needs
improvement.

Eight Golden Rules of User Interface design

1. Consistency-
The mobile application will provide consistency throughout the
application. The Visitor signin
class will provide proper and organized spacing within
each of the text fields so they are not on top of each other. The list that returns all
visitor information will be aligned horizontally in order to become organized.
2. Shortcuts-
The mobile app will be simple and provide shortcuts for all users
regardless of age. The Visitor sign in page will allow the user to reroute back to the
home screen without potential problems allowing for easy access.
3. Informative Feedback-
The project will have no rogue buttons. Every widget on the
screen will have a purpose and action. All button will perform an action and all
TextViews and EditText widgets will have interactions with the user. The Visitor list
will be displayed in a way that will be presentable to the user.
4. Yield Closure-
Once the user submits information and all text fields have been
submitted a confirmation message will be displayed stating that the user has been
successfully signed in. If there are one or more text fields left empty, a message will
be displayed stating that all fields must be filled. In the end, the user will know when
the signin
process has ended.
5. Handle Errors-
The Signin app will be able to handle all internal errors as well as
potential user errors. If there are empty text fields when the user submits his/her
information, a message will appear informing the user to fill all fields. When faculty
attempt to sign into the faculty page, if the wrong password has been entered, instead
of crashing, a Toast message will show onto the screen stating that the wrong
password was entered.
6. Easy Reversal of Actions-
If the user spells information incorrectly, they be allowed to
fix their mistakes by reinitializing
the keyboard.
7. Internal locus of control-
There will be no surprises to the user. All aspects of the
project will perform as expected. There will be no rogue functions that come into play.
8. Short term memory load-
While navigating through different pages, the user will not
be required to remember any information from other pages. Everything the user
needs will be available on the current page.
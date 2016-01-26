# Meeting Minutes

Minutes are not kept for daily stand-ups. They are only kept for significant team meetings, client meetings and PM meetings.

Minutes were not taken for the first few meetings of the year. The first meeting with recorded minutes was on September 13.

# January 26 - Prof Meeting, 12:40 pm
* The pathfinder website
  * Cluster map view
  * New cluster
  * New DSL - YAMLish
* Android
  * Doesn't break if id's are the same for different models
  * Customer view/Employee view
  * Gets chimneys
* Server
  * App id in header not in the model request
  * Switched to root cluster

# January 12 - Prof Meeting, 12:40 pm
* Website updated
  * dashboard
  * App ids
  * objective functions
* Ios app
  * show off objective functions
* Going to look into larger request sizes than five transports and commodities
* SSL cert added
* Android Sample app is getting there
* Response time of container engine
  * Switched CPU types GCP
* Next Sprint
  * Try bigger sets to see if linear programming is fast enough
  * SSL for web sockets
  * Get further in Android sample app
  * Add clusters on the website
  

# January 5 - Prof Meeting, 12:40 pm
* Julia problems
  * JUMP macros
  * Data binding
* Server websocket updates
  * Clusters by path
  * New websocket api
* Android SDK notifications done
* Google maps size requirements are very small (10x10 matrix)
  * Might need to use something else
* Scaling could end up being a problem

# December 8 - Prof Meeting, 12:45 pm
* Mike meeting last week
* Getting Julia started
* Linear programming, Sudoku with Julia example
* Turning Sudoku into a web service
* Routing linear programming problem
* Google maps matrix request

# November 11 - Prof Meeting, 9:55am
* Showing Chimney Swap

# November 4 - Prof Meeting, 9:55am
* Putting up Cocopods
* Get some developers using it soon
* Android SDK will be started next quarter
* More polish, testing
* Vehicles were changed to transports
* SDKs are changing a lot at the moment
 * Versions can be temporary rolled back easily
* Bought domain name

# November 3 - Client Meeting  
* Landing page in progress
* iOS SDK on Cocopods
* JavaScript use callbacks
* Status are up
* Stick with x.x.x numbering conventions
* Applied to LetsEncrypt beta program
* Got a domain for Pathfinder

# October 28 - Prof Meeting, 9:55am
* We had a demo for Mike
* iOS and JavaScript SDKs are about half done, maybe
* Scaling Pathfinder
* Promises
* Usability study
* Statuses for Commodities and Vehicles
* Something about if GCP breaks, how does it work

# October 21 - Prof Meeting, 9:55am
* Client feedback
  * Mobile design patterns
* showing docs
  * iOS docs
  * Web docs
  * Security plan
* Dan wrote some back-end stuff
* Coding more next week

# October 14 - Prof Meeting, 9:55am
* Refactoring week
  * Added test coverage
  * Travis CI to test
  * Coveralls for test coverage
  * Fixed bugs
* Moving to two week sprints
* Sprint 5
  * iOS dynamic library
  * Cluster based routing
  * JS library
  * Authentication

# October 7 - Prof Meeting, 9:55am
* Demo
* Next sprint will have no new features
  * Increase test features
  * Fix bugs
* After the next sprint we will switch to two week sprints
  * So that features are better quality
* Clusters need to be implemented so that data doesn’t interfere with different people
* Need to document SDKs


# September 29 - Client Meeting  
*  Developers should be able to mint their own tokens for cluster r/w access  
*  Avoid having devs keep track of their own tokens  
*  Tokens can grant permissions to a set of clusters  
*  SDK token cache = good idea  
*  Demo next week. Then, next ~5 weeks on client libraries  
*  Dynamic Swift Framework for iOS  
*  Apiary is sufficient API docs  
*  JSDox  
*  appledoc  
*  **Bigger focus moving forward on internal documentation (e.g. building, testing, etc)**

# September 23 - Client Meeting
* Features to work on next sprint
  * Authenticating Requests
  * Clusters - create on website and specify in web-service
  * Websockets - expose crud API and listen to crud events
* Cluster Hierarchy
  * Recursive Tree Structure
  * Cluster Permissions apply to sub-clusters
  * A cluster contains Vehicles, commodities, and sub-clusters
* Permissions
  * Are cluster leveled
  * Separated into read and write permissions
  * Permissions to a cluster apply to all of its sub-clusters  

# September 16 - Client Meeting, 4:30pm
* Yes to JS SDK  
* No general Java/OSX support  
* No directly hitting API endpoints  
* Sockets/Real-time updates for routes  
* All API calls should be available through sockets  
* 'Define your own comparator' through the web dashboard  
* Client libraries are not administrative  
* DSL for users to define routing function  
* Final details about clusters TBD  
* Keep user stories general (i.e. no 'as an uber driver ...')  
* Separate stories into two groups: Admin and Client  
* Permissions System  
* Clients mint tokens  
* Write down GCP problems  
* Wiki thoughts on GCP (including things like stale documentation)  
* Developer docs - Java/Apple  
* Sample Apps  
* Apiary Docs  

# September 16 - Prof Meeting, 9:55am
* User stories could be APIs
* Get user stories from Mike ASAP
* Turn all user stories into Github issues
* Add mention to Google Maps API under the 'Time' heading of the problem statement  
  
# September 13 - Team Meeting, 1pm
* Each member shared knowledge of the Play Framework acquired throughout the week with the rest of the team.
* Dan explained his research into the Google Maps API. No Java/Scala client exists, only a web API. This API can be used to find distance and time between geographical points.
* Team discussed database for backend. Play Framework is tied to JDBC. From the list of databases with Oracle approved JDBC drivers we selected PostgreSQL due to team familiarity.
  * https://www.playframework.com/documentation/2.4.x/JavaDatabase
  * http://www.oracle.com/technetwork/java/index-136695.html
* Discussed the separation of the web application server from the backend API server.
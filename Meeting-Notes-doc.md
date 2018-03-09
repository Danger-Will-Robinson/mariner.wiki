


3/1/2018
Attendees: Joe, Alex, Sean

Joe has implemented Google OAuth, and has several API calls built into the login service to return 
Moving original database to “CommentRetrieval” microservice. (Alex)
App level DB should store user preferences, analytics. (Sean)
This should be fairly lightweight, could use MongoDB.
2/24/2018
Attendees: Joe, Alex, Sean

Tasks

Sean: Working on main db and server
Alex: Working on YouTube API and YouTube DB.
Joe: OAuth

What we did:

Created SQL database on AWS.
Connected app to AWS.
Created three endpoints in main server that exercise insertion and retrieval from database.
Used Postman to exercise/test endpoints we created.
2/22/2018
Attendees: Joe, Alex, Sean

Where We Are:

Beginnings of API in place, deployed to Heroku, we can:
Get total likes
Get comments
Get comment-author-names
Get comment-author-profile pictures
Proof of concept for pulling comments directly off of DOM made by Joe in the form of a chrome extension.
Sketch of UI drafted.
Sketch of database drafted.
Basic idea of schema in place.
Need to present by 2/29.

Future Direction:

Toolbar:
Could be more flexible than a hardcoded web app.
How do we get all the comments since they don’t all load at once?
Synthesize click to “Load More” button?
Could this be a replacement for the web-app?
Pros: 
Don’t have to hard code compatibility with different services. (YouTube, Twitch, Facebook)
Easier way to get information that already exists. YouTube Data API would require many levels of calls to obtain the same data a DOM traversal can retrieve.
Could be a solution to live-stream scenarios, due to the speed and quantity of comments coming through.
Cons:
Wouldn’t have the app experience we designed.
Resolution:
Make this an additional product to the web-app, after web-app has been fleshed out.
Next Steps:

Database (mySQL)
Schema set up
Fill database with sample data from API
Set up ORMs to set up queries, retrieving data from sample set.
Server (Express)
Basic express server is already built.
Would need endpoints built out for posting to database.
Sentiment Analysis
NPM modules:
Sentiment (https://www.npmjs.com/package/sentiment)
Seems more accurate when identifying negative language.
Salient
Not as accurate.
APIs:
MeaningCloud (https://www.meaningcloud.com/)
Could potentially be used in combination with a sentiment analysis API, that is more sophisticated.
For now, we will build the app with just the npm module.
Authentication (OAuth2)
Requires authentication to get a user’s data (Videos, Playlists, etc)
Front-End
No front-end work this week. (2/22 - 2/29)
Basic index.html is stood up for now.
What front-end do we use? Up in the air for now.
App Architecture
Webpack! Let’s use it. Can be done in a later sprint.

Procedure:

Git Stuff
Need to figure out git rebase workflow.
We should all clone the main repo.
Recommended Flow:
Pull latest changes from master to start (upstream)
Make a branch. Work on this branch.
Once work is good, push up to your fork.
Merge branch to upstream.
Delete your branch.


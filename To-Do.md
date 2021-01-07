Front End 

1) Define exactly what we want a user's "Post" to look like and contain, then create that component. 

- My initial thoughts are that a "post" will have a header of maximum length X, post will also be allowed to have text content and some images (up to max of 2/3) similar to those WSB posts where people send screenshots of their betting accounts. When we view these posts under a "thread" such as in our hot posts section, header should be visible + number of likes/dislikes (this will be backs and lays which are betting terms and low hanging fruit here - we'll have to make an icon for both of these) + link to the thread that the post was posted in (e.g. Golf/US Masters 2020/Top 10 Finish). 

- When you click on a "Post" it will display the full post as well as the comment section underneath. 

2) This is a thought as opposed to a todo. The Home component right now basically has a nav bar on the left which consists of the first "categorisation" of threads - this is in line with Betfair's first categorisation. That is it will be Golf/Rugby/US Presidential Election. All events. Since we are at the *Home* point we are not yet in any specific category, so the Hot Posts will be like a front page where *any* post is a candidate to appear based on its popularity. Whether it was posted in Rugby/European Cup/Winners or Golf/British Open/Top 5. 

As soon as you click on one of the categories, Golf for example we enter a new "universe" of posts. The structure could be the exact same as the home page, that is on the left we have the further breakdown of categories which would be tournaments (US Masters 2021, PGA Championship 2021) and on the right we have "Hot Posts". Since we are in a new universe of posts (golf ones) the hot posts will come from this new subset and can be any post within the golf section (e.g. Golf/US Masters 2021/Top 5, Golf/PGA Championship 2021/Missed Cut). So we can reuse the home page component for the increasing layers of specificity if that makes sense. 

The specificity increases until you get to a *market* which is the most specific categorisation of a bet. i.e. You can't just bet on Golf/US Masters 2021. You bet on Golf/US Masters 2021/Winner. Or Football/Premier League/Man Utd V Liverpool/Final Score. Once you get to a "market" page this is when the components should change. This component will consist of a "market thread" and perhaps other information like the odds being offered across various bookies for that market.  




FAR OUT OBJECTIVES

- Users should be able to tag each other in posts
....
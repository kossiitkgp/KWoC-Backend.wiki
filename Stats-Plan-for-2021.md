**NOTE: THIS IS NO LONGER RELEVANT SINCE THE CREATION OF STATS API v2 IN GO.**

**Background**
The file `generate_statistics.py` is a great script which has served stats for the 5 years. However, it has few drawbacks
1. If fetches all the commits and pull requests every time it is called, without saving the data fetched the previous time.
2. It is used with JSON and CSV files, creating which is an extra overload. 
3. It generates stats in a JSON file, which are hard to handle.
But in KWoC 20, using a SQL DB along with a GUI like `phpmyadmin` has been proved to be effective. So let's use DB for stats too. Hence this issue is expected to be the final issue of this repo.

**What the script does**
It loops through all the projects. For each project, it fetches commits(by hitting `/commits` endpoint of GH API), pull requests(by hitting `/pulls` endpoint of GH API) and checks if the author is a registered student, if so, it saves the commit/PR else discards. It does the same thing periodically.
Another disadvantage is since in one API request, Github provides 30 results, multiple API calls need to be made many times.
But the advantage of doing so is if a new student or new project is entered in the middle, the stats will be generated smoothly, as the new stats are fresh, without relying on stats generated the last time.

**The plan**
Make Separate tables - Commits Table and Pull Requests Table. Each row in both the tables will have 2 keys - one associated with the project in Project Table, other associated with the student(`author` of the commit/ Pull request) in the Student Table. 
Also in for each project in the ProjectTable, there are 2 columns - `last_pull_request_ID`, `last_commit_SHA`
Periodically, we make hit the `/commits`, `/pulls` endpoint and save the **latest pulls and commits only**, irrespective of whether the student is registered in KWoC or not[1].
**Explanation of Latest pulls and commits only:-**
Initially the column values of `last_pull_request_ID` and `last_commit_SHA` will be null. In that case, when you are fetching the stats of that project for the first time, you fetch all the commits and PRs that are dated after coding period start date(using key `created_at` in UTC timezone)  and save the pull requests and commits in the Database. Along with that, save the pull request Id of the latest pull request(the first object obtained in the result array of pull requests) in the `last_pull_request_ID` and similarly save the commit SHA of the latest commit(the first object in the results array of commits).
Next time, when you hit the `/commits`,`/pulls` endpoint for the same project, save pull requests in the database only after the `latest_pull_request_ID` and save the commits in the database only after the `last_commit_SHA`[2],
With this we can ensure that we don't need to make repeated API calls as it will be for sure that the latest pulls requests or commits will be in the first page only.(In no project, more than 30 commits or 30 PRs will be made in an hour(In fact, we will be doing it less than an hour))

**Increase in Speed and Frequency**
With this, we can surely increase the speed of the code executed as it is guaranteed that we will make only 2 API calls for each project. Say we have around 200 projects(a high upper bound) in KWoC. So the number of API calls we will be making is only 400. At max, you can assume 500.  And for one hour Github API rate limit is 5000 API calls. 
That means we can safely update the stats 10 times an hour or for every 6 mins.
Note the speed of code will also be increased For each API request takes at a max of 500ms, that means for each project it takes at maximum of 1 second to fetch the data. Since the DB input output will be faster, we can expect a great increase in speed even with higher number of projects. And, we can keep the frequency of stats updation - for every 15 mins.

**Stats Tables**
In the stats table, we show commit count, PR count, lines of code count of both Project and Student. For every commit and PR saved in DB, we can increase the commit_count, PR_count, lines_of_code count fields in both Student row and Project Row. 

## Additional:-
**Support for different branches**
Last time very few projects had faced issues with stats, because their PRs were not merged in the `default` branch.  It is better to tell mentors to change their default branch at least for a month. But since we have no issue with speed and rate limit of API, we can extend support for commits merged in other branches too.

But again one has to think for how `last_pull_request_ID` and `last_commit_SHA` for each branch in each project will be handled. A Simpler Solution to this can be, keep another column `is_default_branch` for each project in Project Table. Set the default value of that column to be 1. That means by default we will fetch commits from the default branch(as that is what we get by hitting the `/reponame/commits` endpoint). If mentor chooses to use a non-default branch, then for that project `is_default_branch` will be set to 0, and another column `stats_branch` will be filled the name of the branch from which stats(PRs and commits) need to be fetched

 Again to ask whether we commits should fetched from a different branch or not, we can keep a simple `form` on the Mentor Dashboard, which can be tweaked.


[1] - If it seems that fetching all the commits might be too much data to store, we can save only the commits of registered students. The reason for proposing to store all commits was that any newly registered students will not be able to see the commits or PRs made before registration. But this doesn't seem a issue as it is valid to count the student's stats only after he/she registered. Another case, which it is helpful is when user changes his/her username in the middle of KWoC.

[2] - While checking don't forget to check the condition that the commit's / PR's timestamp is after the start date of coding period.

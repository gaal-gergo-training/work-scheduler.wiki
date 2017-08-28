## Developer Method of Work

#### Purpose
---
This document describes how development should be done and how changes to the application should be tracked.

### Links
---
Trello Board: https://trello.com/b/y1HY1Yf8/work-scheduler  
Trello Numbers Chrome Extension: https://chrome.google.com/webstore/detail/trello-card-numbers/kadpkdielickimifpinkknemjdipghaf?hl=en

##### When starting a new development task, follow these instructions:
1. Move the card of the task from `To Do` to `In Progress`.
2. Update your local `master` branch:  
2.1 If you are not on the `master` branch, change to it with `git checkout master`.  
2.2 Pull upstream changes with `git pull origin master`.
3. Create a new feature branch. The name of the new branch should contain the number of the Trello card and a simple description. Example `git checkout -b ws-2#implementing-vacation-entity`.
4. Implement the task. Every commit message should contain the number of the Trello card. Example: `git commit -m "WS-2 - Creating new VacationEntity class."`
5. When you are done, push your solution to a remote branch with `git push origin ws-2#implementing-vacation-entity`.
6. Create a new pull request on GitHub. You can do it here: https://github.com/gaal-gergo-training/work-scheduler/pulls
7. Move the card on Trello from `In Progress` to `In Review`.
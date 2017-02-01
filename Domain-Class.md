###User.java
- id
- name
- userId
- password
- profile

###Issue.java
- id
- subject
- contents
- writer(user)
- writeDate
- status
- label(Labal list)
- milestone(milestone list)
- asssines (user list)
- comment (comment list)

###Label.java
- id
- name
- issue (issue list)
- color

###Comment.java
- id
- writer(User)
- writerDate
- contents

###Milestone.java
- id
- subject
- startDate
- endDate
- issue(issue list)
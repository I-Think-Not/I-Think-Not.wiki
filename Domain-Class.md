###User.java
- id
- name (내이름)
- userId (유저아이디)
- password
- profile (사진경로)

###Issue.java
- id
- subject
- contents
- writer(user)
- writeDate
- status
- label(label list)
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
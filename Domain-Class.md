###User.java
- id
- name (내이름)
- userId (유저아이디)
- password
- profile (사진경로)

###Issue.java
        @Id
	@GeneratedValue
	private Long id;
	@Column(length = 100, nullable = false)
	private String subject;
	@Lob
	private String contents;
	@Column(nullable = false)
	private Date creationDate;
	@Column
	private Date updateDate;
	@Enumerated(EnumType.STRING)
	private IssueState state;
	@ManyToOne
	private User writer;
	@ManyToOne
	private Milestone milestone;
	@ManyToMany
	private List<Label> labels;
	@OneToMany
	private List<User> assignee;
	@OneToMany(mappedBy="issue",cascade=CascadeType.REMOVE)
	private List<Comment> comments;
	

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
###User.java
@Id
	@GeneratedValue
	private Long id;
	
	@NotBlank
	@Column(length = 20)
	private String name;
	
	@NotBlank
	@Email(message="이메일 형식을 사용해야 합니다.")
	@Column(length = 30, unique = true)
	private String userId;
	@NotBlank
	@JsonIgnore
	private String password;
	private String profile;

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
	@Id
	@GeneratedValue
	private Long id;
	@Column
	private String name;
	@Column
	private String color;
	@ManyToMany
	private List<Issue> issues;

###Comment.java
@Id
	@GeneratedValue
	private Long id;
	@ManyToOne
	@JoinColumn(foreignKey = @ForeignKey(name = "fk_comment_to_issue"))
	@JsonIgnore
	private Issue issue;
	@ManyToOne
	@JoinColumn(foreignKey = @ForeignKey(name = "fk_comment_writer"))
	private User writer;
	@Temporal(TemporalType.TIMESTAMP)
	@Column(name = "creation_Date", nullable = false, updatable = false)
	private Date creationDate;
	@Column
	private Date updateDate;
	@Lob
	private String contents;
	@ManyToMany(cascade=CascadeType.REMOVE)
	private List<UploadFile> files;

###Milestone.java
	@Id
	@GeneratedValue
	private Long id;
	@Column(name = "subject", nullable = false)
	private String subject;
	@Temporal(TemporalType.DATE)
	@Column(name = "start_date", nullable = false)
	private Date startDate;
	@Temporal(TemporalType.DATE)
	@Column(name = "end_date", nullable = false)
	private Date endDate;
	@OneToMany(mappedBy="milestone")
	private List<Issue> issues;
	
	private int progressRate;
	private int openIssueCount;
	private int closeIssueCount;
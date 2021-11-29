# ASP.Net Software Tools

## Question 1 (12 marks) – Explain Git
1. What is it?

Git is a software that tracks changes in any set files normally used for programmers to work collaboratively and uploading their source code. The goal of git is to provide speed, data integrity and support for workflows. 

2. What is commit, push and pull

 ### Commit: 
Committing is the process which records the most recent changes made to the repository. Commits are done locally. 

### Push: 
Pushing sends the recent commit history from the local repository to Github. if there is only one person working on a repository then pushing is simple compared to when there are multiple of others working on a repository which means that its has to be pulled before pushing.

### Pull:
A pull grabs any changes made from the GitHub repository and merges them into your local repo. 


3. What is clone
Cloning creates a local copy of the remote repo. This allows you to make all of the edits locally rather than directly to the source files of the original repo. 

4. What is branching
Branching is when a repo is created with content on GitHub. GitHub creates the repository with a single branch. This first branch is the default which is displayed when anyone visits your repository. 

5. What is a pull request
Pull request lets you tell others about the changes that has been pushed to a branch in a repo. Once a pull request is opened, you can discuss and review the potential changes with collaborators and add follow-up commits before your changes are merged into the base branch. 

6. What is an Issue
Issues lets your track your work on github, where development happens. When you mention an issue in another issue or pull request, the issue's timeline reflects the cross-reference so that you can keep track of related work. To indicate that work is in progress, you can link an issue to a pull request.


## Question 2 (2 marks) – Explain what code “minification” is and why it is useful. 

### Minification

Minification is the process of minimizing code and mark-up in your web pages and script files. It's one of the main methods used to reduce load times and bandwidth usage on websites. Minification improves site speed and accessibility, directly translating into a better user experience.


## Question 3 (4 marks) – Explain what Bootstrap is 
Why it is useful for building web interface layouts. How many columns is the bootstrap grid system based on?

Bootstrap is useful because of the ability to make the website responsive and focuses on simplifying the development of the web pages. The Bootstrap grid system is based on 12 columns across a page. These columns can be used singly or grouped together, however Rows must be created to group the columns together. 



## Question 4 (2 mark) – User Sign Up and Login
Explain why it would not be advantageous to build your own user registration and login system from scratch within ASP.net. What system already exists for this type of functionality?

To build an own user registration and login system will be extremely hard as you have to store everything in the database. You will need email verification and reset-password features for that you might need to generate and store a temporary token that is used to activate an account or to reset it. The major issue of building it from scratch is having the risk to leak private emails and password if something goes wrong, it will be extremely damaging to the customers that is using the service. 
In conclusion: it is better to use a third party system such as SimpleLogin just to collect basic user information, email and password with an avatar, It will be triple the amount of work to set up an own user registration and login system.

## Question 5 (2 marks) – What does the question mark (?) in the following method declaration mean?

```java
{
    public ActionResult Details(int? id)
}
```

The question mark is a compact form of a if-else statement that also returns a value. 

## Question 6 (8 marks) – demonstrate your understanding of MVC

a) Explain the different roles of Models, Views, and Controllers in the MVC paradigm. 
b) Where should your business logic predominantly reside (Models, Views, or Controllers)?
c) Can you use C# code in your Views? (yes/no – and then explain)
d) Explain the MVVM design pattern used by Razor Pages

[INSERT ANSWERS HERE]
##### Professional Programming report

* This report is written by Markus André Jacobsen. 

#### Application introduction
NABL: Not a bad (time) logger, is an hour logger written for Android. Our vision was to be a middle ground between corporate heavy systems, i.e. Visma, and casual activity loggers. As described in other places, the application is intended for sole proprietorships or smaller teams. The application is written by three students from NTNU Gjøvik.

#### Choice of language:
Since this application wherein the first-place intended for Android, a couple of languages could be considered. Our main alternatives were Java, Kotlin, and C++, but not limited to; these are most often seen in Android development. We choose to write the application in Java, due to a couple of factors. First being that it has been around a long time, thus featuring a large community, forums, and documentation. Secondly, we have used it in previous projects and assignments before. 

The only real contender was Kotlin. This is a relatively new programming language, which is interoperable with Android, Java, JS, and native. Kotlin is in comparison to Java considered a more modern language and produces cleaner and more compact Android code. 

To conclude, Java is most widely used in Android development, whereas Kotlin is a more modern approach. We saw more advantages in using a familiar language than that of learning Kotlin, given this project's short development period.

#### Development process 
* Some of these points may share similarities with the [IMT3673 report](IMT3673report).

Due to this project being done in parallel with our Bachelor thesis, we did more of a remote development structure. This meant that most of the project management and communication were done through a Kanban board and a chatroom. 
 
![Project management - Taiga](https://i.imgur.com/uXKYk5V.png)

I acted as a project leader in that I created the initial tasks and delegated them. Other team members added additional tasks as the project matured. 

##### Version control
In order to always have a compiling `develop` branch, and ensure the quality of collaborator contributions, 2 security measures where enacted. 

1. Protected branches, only enabling contributions through pull requests. (`Develop` and `Master` have these restrictions)
2. These pull requests had to pass CircleCI, and be reviewed and approved by another developer

These restrictions have a few advantages. It minimizes conflictions, enables peer review, and limits developer responsibility. When submitting a pull request, the responsible developer will immediately see if the contribution is eligible for merge. If not, the developer will have to solve the merge, before anyone is even allowed to merge the PR.  Peer review allows other developers to give feedback and request changes in pull requests, thus ensuring a higher quality of the contributions. Additionally, validate that appropriate tests are in place. As mentioned briefly before, this workflow will also limit developer's responsibility. This is because only a few developers are tasked with reviewing PRs, while the owner of the PR will have to take actions to comments and change requests. 

In this project where I mainly responsible of doing PR reviews, approve and merge them. Another developer had to review my contributions.        

**WIP**

    Group discussion
        How you controlled process and communication systems during development
        Use of version control systems, ticket tracking, branching, version control
        Link to programming style guide including how to comment code.
        Use of libraries and integration of libraries
        Professionalism in your approach to software development
        Use of code review
    You will include an individual discussion on 
        A link to, and discussion of, code you consider good.
        A link to, and discussion of, code you consider bad.
        A link to two pieces of code, a before and after refactoring.  This will include a discussion of why the code was refactored
        A personal reflection about professionalism in programming 
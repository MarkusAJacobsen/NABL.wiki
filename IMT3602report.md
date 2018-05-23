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

We borrowed a practice from Scrum called "Wack-a-mole". This is in short about how to handle bugs. When a developer discovers a bug, he must either fix it right away or report it as an issue on Github. The purpose of this practice is to reduce the clutter of bug related tasks in our backlog. 

##### Version control
In order to always have a compiling `develop` branch, and ensure the quality of collaborator contributions, 2 security measures where enacted. 

1. Protected branches, only enabling contributions through pull requests. (`Develop` and `Master` have these restrictions)
2. These pull requests had to pass CircleCI, and be reviewed and approved by another developer

These restrictions have a few advantages. It minimizes conflictions, enables peer review, and limits developer responsibility. When submitting a pull request, the responsible developer will immediately see if the contribution is eligible for merge. If not, the developer will have to solve the merge, before anyone is even allowed to merge the PR.  Peer review allows other developers to give feedback and request changes in pull requests, thus ensuring a higher quality of the contributions. Additionally, validate that appropriate tests are in place. As mentioned briefly before, this workflow will also limit developer's responsibility. This is because only a few developers are tasked with reviewing PRs, while the owner of the PR will have to take actions to comments and change requests. 

In this project where I mainly responsible for doing PR reviews, approve and merge them. Another developer had to review my contributions. 

##### Programming style
We did not have a group discussion about a definitive coding style. However, we have a mutual agreement on certain policies through earlier projects. We did, in addition, follow our IDE's (Android Studio) default code style schema. I will In the following paragraphs summarize them. 

###### Indentation
* Each indentation is done with four spaces. Our IDE replaces a "tab" with four spaces. 
* Brackets are used in the same line as their construct. Includes ' ( { [ '
* If, for, and while use brackets, even though they only contain 1 line.

###### Spacing
* If, for, and while statements use spaces where logical separations, e.g. `for(int i_=_0;_i_>_a;_i++)`
* Binary operators should have a start and trailing space. 

###### Identifiers
* Packages: Only contain small letters. 
* Classes, Enums, Interfaces: Start with a capital letter, then follow camel-case
* Local/class non-const Variables, methods: Start with a small letter, then follow camel-case
* Constants: All capitalized, separate with an underscore. 
* Naming convention: As logical as possible, try to explain what the purpose of the instance is. 

###### Comments
Since we have developed this program using Java, a natural choice is to use Javadocs. This is a way of auto-generating documentation. Each `public, package private, or protected` method variable gets a header comment, which states the purpose, receiving params and return types. 

We have minimised in-line comments, as we feel good code should express the purpose and logic by itself. There are some exceptions; tricky algorithms or bad third-party logic can be commented to help other developers. 

###### Misc
* Use the correct modifiers. 
  * Java has the following non-access modifiers: `static, final, abstract, synchronized, and volatile` and the following access modifiers: `private, public, protected` as well as package private denoted by zero modifiers.
* Instantiate variables as close to the usage as possible, or where it is easier for another developer to see the usage. 

##### Library integration
We use [Gradle](https://gradle.org/) as our build program. This enables us to configure third-party dependencies against Gradle via build scripts. In this section will I present and explain the libraries used in NABL.

###### Production
* [GSON](https://github.com/google/gson) - Library for handling marshalling and de-marshalling Json and Java Classes
* [Butterknife](https://github.com/JakeWharton/butterknife) - A cleaner way of binding GUI components to Java code
* Misc Firebase - Google cloud backend solution. We utilise their Firestore DB and their login solution through Firebase UI
* Misc Android libraries - Certain default Android libraries enabling us to use Android functionality 
* Mulitdex
* [Apache Commons](https://commons.apache.org/) - This is specifically used for generating unique IDs for our DB. Enabling us to better control IDs, as well as not relying on asking for last inserted ID from the network.
* PoisShadow - Allowing us to use the necessary functionality to generate excel documents on Android
* [Joda-time](https://github.com/JodaOrg/joda-time) - Replacement library for Android time and calendar handling. Used in generating the summary reports in Excel.
###### Testing
* Mockito - Allow creating mocks and spy objects
* JUnit - Enables unit testing 
* Espresso - Used in testing views without an emulator or physical device

##### Good code example 

##### Bad code example

##### A refactored example

##### Professionalism

**WIP**

    Group discussion
        Professionalism in your approach to software development
    You will include an individual discussion on 
        A link to, and discussion of, code you consider good.
        A link to, and discussion of, code you consider bad.
        A link to two pieces of code, a before and after refactoring.  This will include a discussion of why the code was refactored
        A personal reflection about professionalism in programming 
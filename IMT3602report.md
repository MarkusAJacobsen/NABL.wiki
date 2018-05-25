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
 
<p align="center">
  <img src="https://i.imgur.com/uXKYk5V.png" alt="Project management - Taiga">
</p>

I acted as a project leader in that I created the initial tasks and delegated them. Other team members added additional tasks as the project matured. 

We borrowed a practice from Scrum called "Wack-a-mole". This is in short about how to handle bugs. When a developer discovers a bug, he must either fix it right away or report it as an issue on Github. The purpose of this practice is to reduce the clutter of bug related tasks in our backlog. 

The hardest part of working on a project with a relatively small timeframe and with other team members is, in my opinion, to control everything and everyone. This includes the strictness in code reviews and managing developer tasks. This is subjects which I discuss in details later but is worth mentioning in this chapter. Especially strictness in code review became a problem. Comments and change requests from my side were ignored by other developers in pull requests. As a consequence, I find violations of code styles and best practices throughout the code base. This is bad, but on the other hand is not a threat to the code itself, and is relatively easy cleaned up in the future.  

##### Version control
In order to always have a compiling `develop` branch, and ensure the quality of collaborator contributions, 2 security measures where enacted. 

1. Protected branches, only enabling contributions through pull requests. (`Develop` and `Master` have these restrictions)
2. These pull requests had to pass CircleCI, and be reviewed and approved by another developer

These restrictions have a few advantages. It minimizes conflictions, enables peer review, and limits developer responsibility. When submitting a pull request, the responsible developer will immediately see if the contribution is eligible for merge. If not, the developer will have to solve the merge, before anyone is even allowed to merge the PR.  Peer review allows other developers to give feedback and request changes in pull requests, thus ensuring a higher quality of the contributions. Additionally, validate that appropriate tests are in place. As mentioned briefly before, this workflow will also limit developer's responsibility. This is because only a few developers are tasked with reviewing PRs, while the owner of the PR will have to take actions to comments and change requests. 

In this project where I mainly responsible for doing PR reviews, approve and merge them. Another developer had to review my contributions. 

We did not utilise smart commits in this projects, we did, however, have some guidelines on commits and branching methodology, as explained in the next paragraphs. 

###### Commits
Avoid using `WIP` or another obscure commit message text, it should express in short what the commit achieves or changes. The header should be as concise and precise as possible, where the developer felt like adding more, he must either add it as a comment on Github or use the commit description field, as explained [here](https://stackoverflow.com/a/36427485/7036624). 

Developers should commit code regularly, this means that even when partial wanted functionality is implemented, this should be committed.

###### Branching 
We based our branching model on an article by Vincent Driessen, "[A successful Git branching model](https://nvie.com/posts/a-successful-git-branching-model/)", this is a model which I and colleagues have followed in many projects. It states that there should always be a core set of branches: `Develop` and `Master`. `Develop` will always contain the latest stable developer code, and is sometimes referred to as the "integration branch", since it houses code meant to be included in the next release. `Master` contains the code of the latest "production-ready" code. Further, new branches should originate from `Develop`, and is separated into three categories: `release`, `feature`, and `fix`. We did only utilise the last two in our project. `Feature` branches denote the introduction of a new feature, while `fix` branches corrects a bug or does a smaller hotfix. 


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
* Classes, Enums, Interfaces: Start with a capital letter, then follow camel-case.
* Local/class non-const Variables, methods: Start with a small letter, then follow camel-case.
* Constants: All capitalized, separate with an underscore. 

###### Naming conventions
* As logical as possible, try to explain what the purpose of the instance is. 
* Interfaces should be suffixed with an I.

###### Comments
Since we have developed this program using Java, a natural choice is to use Javadocs. This is a way of auto-generating documentation. Each `public, package private, or protected` method variable gets a header comment, which states the purpose, receiving params and return types. 

We have minimised in-line comments, as we feel good code should express the purpose and logic by itself. There are some exceptions; tricky algorithms or bad third-party logic can be commented to help other developers.

Interfaces should contain the Javadoc for the declared methods, such that the implementations should either contain no documentation or refer to the interface method via `{@inheritDoc}` 

###### Misc
* Use the correct modifiers. 
  * Java has the following non-access modifiers: `static, final, abstract, synchronized, and volatile` and the following access modifiers: `private, public, protected` as well as package private denoted by zero modifiers.
* Instantiate variables as close to the usage as possible, or where it is easier for another developer to see the usage. 

##### Library integration
We use [Gradle](https://gradle.org/) as our build program. This enables us to configure third-party dependencies against Gradle via build scripts. In this section will I present and explain the libraries used in NABL.

###### Production
* [GSON](https://github.com/google/gson) - Library for handling marshalling and de-marshalling JSON and Java Classes
* [Butterknife](https://github.com/JakeWharton/butterknife) - A cleaner way of binding GUI components to Java code
* Misc Firebase - Google cloud backend solution. We utilise their Firestore DB and their login solution through Firebase UI
* Misc Android libraries - Certain default Android libraries enabling us to use Android functionality 
* Mulitdex - Necessary for us to be compatible with the Apache Commons Library
* [Apache Commons](https://commons.apache.org/) - This is specifically used for generating unique IDs for our DB. Enabling us to better control IDs, as well as not relying on asking for last inserted ID from the network.
* PoisShadow - Allowing us to use the necessary functionality to generate excel documents on Android
* [Joda-time](https://github.com/JodaOrg/joda-time) - Replacement library for Android time and calendar handling. Used in generating the summary reports in Excel.
###### Testing
* Mockito - Allow creating mocks and spy objects
* JUnit - Enables unit testing 
* Espresso - Used in testing views without an emulator or physical device

##### Good code example 
In this project, we used an architectural pattern called MVP (Model-View-Presenter) for managing our GUI. This code example will have a breakdown and explanation of the structure in one of our MVP views. 

<p align="center">
  <img src="https://i.imgur.com/KEETz78.png" alt="MVP">
</p>
The image above illustrates the MVP pattern, it is different from MVC in various interactions between the components are. A presenter contains an instance of a view, this is relevant in my example as it is referenced multiple times.
PS: Comments are removed from the examples to improve readability.


The following files are included in the example:

[IAbstractMvcView.java](https://github.com/MarkusAJacobsen/NABL/blob/develop/app/src/main/java/com/ntnu/wip/nabl/MVCView/IAbstractMvcView.java) - Interface

[IProjectInputView.java](https://github.com/MarkusAJacobsen/NABL/blob/develop/app/src/main/java/com/ntnu/wip/nabl/MVCView/projectInput/IProjectInputView.java) - Interface 

[ProjectInputView.java](https://github.com/MarkusAJacobsen/NABL/blob/feature/logEntries/app/src/main/java/com/ntnu/wip/nabl/MVCView/projectInput/ProjectInputView.java) - Class 

The first interface, IAbstractView specifies behaviour which is common for all future view implementations. This interface makes sense since multiple clients use the same set of methods, thus allowing control and easy extendability.

```java
public interface IAbstractMvcView {
    View getRootView();
    void setActionBar(ActionBar actionbar);
    void setActionBarTitle(String title);
}
```
The next interface is `IProjectInputView`, which extends `IAbstractMvcView`, and declares additional methods. The reason for having such specific interfaces is to limit each invidiual interface's responsibilities and encouring reusability. 
This interface declares another interface `ProjectInputListener` which dictates outgoing behaviour, enabling triggering of methods in the Presenter by the view.   

```java
public interface IProjectInputView extends IAbstractMvcView{
    interface ProjectInputListener {
        void dateFieldPressed();
        void invalidDateSupplied();
        void getEditWarningDrawable();
    }

    void registerListener(ProjectInputListener listener);
    String getProjectId();
    String getProjectName();
    String getStreet();
.
.
.
```

The third part of this code example is the `ProjectInputView` class, which implements the previous interfaces. I have included the first few lines of the class, these illustrate both some `private` members and the usage of one of our libraries `ButterKnife`. I have additionally included one method which I wanted to highlight.

```java
public class ProjectInputView implements IProjectInputView, DatePickerDialog.OnDateSetListener {
    private View rootView;
    private ProjectInputListener listener;
    private int warningColor = Color.RED;
    private Drawable editWarning;

    @BindView(R.id.projectId) TextView mProjectId;
    @BindView(R.id.projectName) TextView mProjectName;
    @BindView(R.id.street) TextView mStreet;
.
.
.
    @Override
    public boolean checkValidity() {
        boolean emptyFieldsPresent = true;

         for(TextView fieldToCheck : inputRequiredFields) {
            if(fieldToCheck.getText().toString().trim().equals("")) {
                setWarningDrawable(fieldToCheck);
                emptyFieldsPresent = false;
            } else {
                tryToRemoveDrawable(fieldToCheck);
            }
        }
        return emptyFieldsPresent;
    }
.
.
.
```

Breakdown of the `private` members: 
* `rootView` - This is the [Android View](https://developer.android.com/reference/android/view/View) which this class is responsible for building and returning to the Presenter. 
* `listener` - A registered listener enabling the class to trigger listener specific functions (ref `ProjectInputListener` in the `IProjectInputView` interface. 
* `warningColor` - Default color for `editWarning`. 
* `editWarning` - Icon to display the user on issues with user-inputted data, must be sat by the controller

In traditional Android Java, you have to find GUI elements as such: 
```java
    private Button save;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        save = (Button) findViewById(R.id.saveButton);
```
Two problems arise with this in regards to our application. Firstly, we have made our Presenters implement the Android [Activity](https://developer.android.com/reference/android/app/Activity), meaning that we do not have access to the `onCreate` routine in any views. Secondly, there exist libraries handling this way cleaner. The `@BindView()` annotation is from the ButterKnife library, and replaces the above code listing with a one-liner, declared in a similar fashion as a variable. 

The rest of this chapter will be dedicated to talking about the one method which I included. `checkValidity()` has one responsibility - check if any of the required fields in the project input view GUI is empty. It contains one boolean `emptyFieldsPresent` which is either true or false at the end of the method, depending on the validity. The first code to run is a `for` loop, this loops through a class private list called `inputReqiredFields`, which contains all the TextViews determined to require valid user input at submission. Each iteration of the for loop contains an `if.. else` statement. This checks if the `fieldToCheck` contains any characters besides spaces. If it doesn't, a function for setting the warnings in the field is triggered and our boolean is set to false. If it does contain any text, we will try to remove previously sat warnings in the text field. The 2 possible functions which the `if... else` may call where originally in the method itself, but where later extracted out to their own functions. The last thing the method does is to return the `emptyFieldsPresent` variable. 

Lastly, I will summarise why I think this is a good code example. Firstly, when you have multiple methods which multiple classes use or should use; the extraction of them to interfaces is logical, cleaner, and allows me to quickly make enact changes across all implementing classes. The same goes for the view specific interfaces. The code example shows the usage of libraries to make the code more concise and is a more modern approach. The single method I have discussed has only one responsibility, is separated into multiple methods, uses informative variables names, and has a low cognitive complexity. 

##### Bad code example
The file included in this example: 
[ExportController.java](https://github.com/MarkusAJacobsen/NABL/blob/develop/app/src/main/java/com/ntnu/wip/nabl/MVCControllers/ExportController.java) - Class

This method takes in an instance of [TimeSheet](https://github.com/MarkusAJacobsen/NABL/blob/develop/app/src/main/java/com/ntnu/wip/nabl/Models/TimeSheet.java), (one of our own models), creates a filename, create a file, and return the files absolute path.

```java
1 private String timeSheetName(TimeSheet sheet) {
2        DateTime dt = new DateTime();
3
4        String name = "timesheet_";
5        name += sheet.extractPeriod();
6        name += "_"+dt.toDate().getTime();
7        name += ".xlsx";
8
9        File file = new File(Environment.getExternalStorageDirectory().getAbsolutePath(), name);
10       System.out.println(file.getAbsoluteFile());
11       System.out.println(file.getAbsolutePath());
12       return file.getAbsolutePath();
13    }
```
The first thing you notice with this method is the name, it limits itself to something with a timesheets name, but does in fact also create a file. Therefore, should be called `createFileWithTimeSheet`, or something simular. My secound problem with this method is that the `dt` variable should be declared as `final` since it is not further modified. 

The third problem is that line 4 and 7 should be class private constant variables instead and given more appropriate names like `TIME_SHEET_FILE_NAME` and `EXCEL_POSTFIX`. They should be constants since they are such important variables in this class and thus make them easier to see and change by placing it at the start of the class. 

The binary operator `=+` is an unnecessary shortcut since Java offers more precise and safer solutions for string concatenation, such as the [StringBuilder class](https://docs.oracle.com/javase/7/docs/api/java/lang/StringBuilder.html).

If the method name change as suggested previously is done, then line 4 to 7 could in-fact be extracted to a separate method either like this: 

```java
private String createTimeSheetFileName(Date date, TimeSheet timeSheet) {
    final StringBuilder sb = new StringBuilder();
    sb.append(TIME_SHEET_FILE_NAME);
    sb.append(sheet.extractPeriod());
    sb.append(SEPARATOR);
    sb.append(date.toDate().getTime());
    sb.append(EXCEL_POSTFIX);
    return sb.toString();
}
```

or by using creating a String builder method like this: 
```java 
private String createString(String... params){
    final StringBuilder sb = new StringBuilder();
        for(String param : params) {
            sb.append(param);
        }
        return sb.toString();
}
```
The latter method could be useful for many classes and therefore, may be placed in a globaly accesable `Utilitis` class. 

My final issue with this code example is line 10 and 11, which I suspect is debugging statements not removed. Either way, since this is an Android application, these statements should either be replaced by a logger or a [Toast](https://developer.android.com/guide/topics/ui/notifiers/toasts) message, if the developer wants to express this information to the user.

##### Bad code example - architecture
Files included: 

The entirety of the [Observers folder](https://github.com/MarkusAJacobsen/NABL/tree/develop/app/src/main/java/com/ntnu/wip/nabl/Observers) and [Subscriptions.java](https://github.com/MarkusAJacobsen/NABL/blob/develop/app/src/main/java/com/ntnu/wip/nabl/Network/Subscriptions.java)

I wanted to include this code example as it presents a realisation I had about an architectural aspect with our application. This example will be about our current way of tackling asynchronous returns from our networking routines, and how I want to change it. As of now, we use an observer pattern and has the UML diagram as shown below. 

<p align="center">
  <img src="https://i.imgur.com/L5UPlh5.png" alt="NablObserverUML">
</p>

The observer pattern in itself is really simple and powerful, my problem with it is the number of concrete observers to create and the fact that there are a cleaner and more concise pattern for this: the dispatcher pattern (reactor). We did in the latter stages add-in, after talking it through it Mariusz Nowostawski, the `update(Subscription)` routine in the abstract observers. This does make our implementation easier and a little more precise, but does, funnily enough, resemble functionality that of the dispatcher pattern. In this is the `update()` routines are replaced with a `dispatch` routine, which takes two parameters: an event, and a generic object representing the data to be returned. 

<p align="center">
  <img src="https://doanduyhai.files.wordpress.com/2012/08/dispatcher1.png" alt="Dispatcher">
</p>

[Image URL and source](https://doanduyhai.wordpress.com/2012/08/04/design-pattern-the-asynchronous-dispatcher/)

This pattern introduces a dispatcher, which manages the EventManagers, which can be compared to the observers. A dispatcher is between the subjects and EventManagers, thus removing the need for every subject to register with an observer. The reactor pattern solves some server specific issues, but I think it would be a neater and cleaner solution in our application. 

##### A refactored example
I will in this example look at a method from [TimeSheet.java](https://github.com/MarkusAJacobsen/NABL/blob/develop/app/src/main/java/com/ntnu/wip/nabl/Models/TimeSheet.java) - Line 390-427

The purpose of this method two things, first take a range of days (not as a param, but a class variable) and determine the range of months they span. Then return that month range as an String, e.g. 02.03.2018-15.03.2018 => "Mars" or 02.03.2018-03.04.2018 => "Mars-April". 

```java
1 public String extractPeriod() {
2        if (workDays.size() == 0) {
3            return "NONE";
4        }
5
6        WorkDay earliest = workDays.get(0); // Start with the first in the list
7        WorkDay last = workDays.get(workDays.size()-1); // Last in list is probably last
8
9        if (workDays.size() == 0) {
10            last = workDays.get(0);
11        }
12        // Loop the workdays to see if the extraction is ordered
13        for (WorkDay day: workDays) {
14            // Is it the same object as earliest?
15            if (day != earliest) {
16                if (day.getDay().before(earliest)) {
17                    earliest = day;
18                }
19            }
20
21            // Is the day after the last?
22            if (day != last) {
23                if (day.getDay().after(last)) {
24                    last = day;
25                }
26            }
27        }
29
30        // Earliest and last within same month
31        if (earliest.getDay().get(Calendar.MONTH) == last.getDay().get(Calendar.MONTH)) {
32            return earliest.getDay().getDisplayName(Calendar.MONTH, Calendar.LONG, Locale.getDefault());
33        } else { // Else create April - june
34            return earliest.getDay().getDisplayName(Calendar.MONTH, Calendar.LONG, Locale.getDefault())
35                    +" - " + last.getDay().getDisplayName(Calendar.MONTH, Calendar.LONG, Locale.getDefault());
36        }
37    }
```

The first thing I notice with this method is the two `if` statements starting at line 2 and 9. Firstly, these two does the exact same check: `(workDays.size() == 0)`. Secondly, since the first if does a `return`, the last if is never run. Also, notice how the second if checks if `workDays` is empty, then if true set `last` to the first element in the `workDay` list, effectively setting it to null. These `if` statements also checks `List.size() == 0`, this is frowned upon as Java Lists already have a dedicated function for doing this. To summarise, these to `if`s could be rewritten as such:

```java
if(workDays.isEmpty()) {
    return null;
}
```

Lines 7 and 8 declares and sets two variables. These are supposed to be the first and last item in the `workDay` list. I have a couple of issues with these lines, the first being the unnecessary in-line comments. These state something completely obvious, but by removing them would I also change the variable names to be more expressive. When setting the `earliest` variable we use `List.get(0)` to extract the first element. 0 could be considered a "magic number", but is in my opinion okay. When setting the `last` variable, we use `List.get(List size - 1), if we did not have the initial check could this be a candidate for producing an out of bounds exception. That is if `workDays`' size where 0 we would try to extract -1. This way of getting a list's last item is generally what's recommended by StackOverflow, there are however Libraries which supplies various utility methods for Java, I will for this refactoring use [Google Guava](https://github.com/google/guava). Below is line 7 and 8 rewritten.

```java
WorkDay firstDay = Iterables.getFirst(workDays, null);
WorkDay lastDay = Iterables.getLast(workDays);
```

The `for` loop checks if the `workDays` list is unsorted by checking that each element's date is not before or after the `earliest` and `last` dates. The loop could, in my opinion, be replaced with a method, and instead of doing the loop logic should instead sort the list. Then have a local variable of the `workDays` list, and sort it at the beginning of the method and the variables after the sort. `workDays` comes from `TimeSheet`'s contractor, and should in-fact be sorted there, then we could assume that the list is already sorted when reaching the `extractPeriod()` method. I will, to illustrate my points include the sorting method and utilise said local variable.

The last `if` checks if `earliest`' and `last`' dates are within the same month if so return one string formatting, if not return another string formatting. The statements in this routine are quite long and are partly because of Android Calendar's syntax. Away if lighten the check in the `if` is to assign to local variables, instead of fetching the months in the check. In addition to making it easier to read is it also easier to debug. If any exceptions are thrown in the check only one line will come up in debug, but by separating it the real faulty line will be evident.

Instead of having to possible exit points in the last `if`, a placeholder should be used to hold the return value, and then have one return at the end of the method. Additionally, both the `if` and `else` does almost the same, so fetching the Calendars display name should be extracted to its own function.  

Below final refactored method. 

```java
private static final String SEPARATOR = "-";

public TimeSheet(Context context, Company company, User user, List<WorkDay> workDays) {
        this.context = context;
        this.user = user;
        this.company = company;
        this.workDays = workDays;

        sortWorkDays();
        inizializeTimeSheet();
}

public String extractPeriod() {
    if(workDays.isEmpty()) {
        return null;
    }

    final WorkDay firstDay = Iterables.getFirst(workDays, null);
    final WorkDay lastDay = Iterables.getLast(workDays);

    final Calendar firstWorkDayCalendar = firstDay.getDay();
    final Calendar lastWorkDayCalendar = lastDay.getDay();

    final int firstMonth = firstWorkDayCalendar.get(Calendar.MONTH);
    final int lastMonth = lastWorkDayCalendar.get(Calendar.MONTH);

    String toBeReturned = getCalendarDisplayName(firstWorkDayCalendar);

    if(firstMonth != lastMonth) {
        toBeReturned += SEPARATOR + getCalendarDisplayName(lastWorkDayCalendar);
    }

    return toBeReturned;
}

private void sortWorkDays() {
    workDays.sort(Comparator.comparing(WorkDay::getDay));
}

private String getCalendarDisplayName(Calendar date){
    return date.getDisplayName(Calendar.MONTH, Calendar.LONG, Locale.getDefault());
}
```

##### Professionalism
Programming and professionalism are, in my opinion, largely based on experience. Meaning that you can only get so far with theory, and need perform your craft to go further. You will, as a programmer, always learn and experience new things, this is due to the nature of our field. Being an effective member of a team is crucial to any team-based crafts. I will in this section reflect upon some of my thought on professionalism in programming. 

Being a good programmer and being a good team member is a balance, at least in the early years of being a professional programmer. In our field, there is a common practice to be caught up in minor details, refactoring, and time-consuming tasks with little overall value. You have to, in my opinion, balance the amount of time spent perfecting code, and the time spent producing real value for your employer. I am not stating that code quality is not important, but rather that this is a skill you must develop with experience and over time. For other departments, such as upper management or departments waiting for a delivery, modules/applications/systems are more important than if you write your "if" statements a little more concise. This may be relevant to your manager or other team members, but is a skill perfected over time, and learning to take a step back and see the larger picture is more important.

When taking part in a team you have to adapt more than when working alone or with close friends. This means that you may have to be more compromisable, hearing everyone out, and realising to yourself that others may have better solutions. This is also the main way you gain new experience, by learning from more seasoned programmers. I believe this is hard for many people and will result in you falling out with colleagues. A team is only as strong as their weakest members, therefore is it the rest of the team's responsibility to strengthen them. The team should not be an arena for competition, but an encouraging environment. I believe that being a modern professional programmer means that you have to always be hungry for new knowledge, learn to work with other people and be able to see cases from multiple sides. This will, in the end, result in a more enjoyable workday and push your skill and experience further.

###### Professionalism in this project
I have previously touched upon some of the professional aspects of this project, including the methods and the reason why. This paragraph will be dedicated to take a step from the technical and summarise professionalism in this project.                    

We have had more of an open source methodology, than anything else. We sat up methods for ensuring code quality and had task boards to control development. I acted as a project leader, thus being able to manage and direct everything. Due to the short time spent in developing the application, we deemed various project management methods to not be necessary or too much overhead. However, as a consequence, some misunderstandings occurred about the use cases and requirements.

Even though pull requests had to go through automated build tests and peer-review, the focus on code quality was not optimal, as we saw it in comparison with the time left. This was unfortunate, but as this project is scheduled to be developed further, future clean-ups are possible and should be prioritised.

So to close up, we had in this project more focus on professionalism than in earlier projects. But as the time constraint were too great, some slipped our minds. I definitely believe that it is possible to have a short effective development period, while still making sure that aspects such as project management are fully cared for.

##### Personal note on the professional programming course
I wanted to add a small reflection about the professional programming course as I have enjoyed it very much (totally not flattery btw). The thing which separates this course from any other is what we learn and how we are taught it. It introduces a completely new structure than that we are accustomed to, in a good way. It is taught through experience compared to a compendium. One of the greatest thing I got out of it where the encouragement of doing self-reflection, leading to thoughtful and theoretical debates with other lecturers. This course aims to prepare developers for the professional, through several subjects. This is something which we have never been exposed to in other courses, and have truly been an eye-opener.          
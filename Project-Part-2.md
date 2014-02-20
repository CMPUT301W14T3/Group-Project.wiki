## Requirements Specification (Good)
Describe, using detailed textual use cases, the tasks for completing each type of entry. For each user story in the project description, add a reasonable set of verifying tests. For easier reference (such as in planning), number the use cases and user stories. This information will likely evolve and should be maintained up-to-date in your team wiki. A "surprise" change will be introduced after project part 2.

 * \- the use cases' relation to your UI is somewhat unclear since the mockup is incomplete
 * \+ numbered use cases and user stories
 * \- some use cases are confusing: eg. 11.1
 * ~ tests exist, but are very minimal, they don't illustrate much of anything
 * ~ a bunch of your links are broken in the use cases

## Release Planning (Satisfactory)
Plan the major use cases and user stories that need to be done in the three week period between the end of project part 2 ( Feb 29) and the end of project part 3 (March 12), and what will be deferred until later. (This plan can be done near the end of project part 2.) This plan will likely evolve and should be maintained up-to-date in your team wiki. This will be used to help track progress on completing the requirements.

 * \+ used issue tracker
 * \- just made a bunch of milestones, with no tickets or due dates
 * \+ chose your user stories
 * \- but I can't tell when they are supposed to be done

For the next part: I want each task as a ticket (not a milestone!). Milestones should be given dates and tickets should be assigned to them. This makes it easy to browse the issue tracker and see what should be done and when. You should have one milestone per week, and the issues in each milestone should line up with what you are planning to hand in.

## OOA (Unsatisfactory)
Document your initial object-oriented analysis using a UML class diagram (or diagrams), focusing on the most important anticipated classes, interfaces, and relationships. You may add attributes and methods if known. Add notes if the purpose of a class or interface is likely not clear to an outsider. The diagram(s) must be developed using eUML2 or drawn very nicely, and embedded as image(s) in your team wiki. The diagram(s) will likely evolve.

A useful resource when making UML diagrams: http://www.holub.com/goodies/uml/

 * \- why is each name prefixed with "object:" ?
 * \- you have a ton of relations, many of which are pretty unclear. Use relationship labels to show WHY there is a relationship between two classes
 * \- Comment has a bunch of rep
 * \- didn't include an UML for your activities
 * \- only really have the M of MVC . No controllers, no views :(
 * \- no UML for data classes - how does the data get from the server to your app?
 * \- what does Thread.gotoTopComment(comments) do? Same for jumptoParent().. are these navigation methods for the user? Those DO NOT belong in the model classes.
 * \- there are no access modifiers anywhere (at least some of the included attributes would probably be private, and if the methods aren't public they will not be very useful.)
 * \- no return types on your methods
 * \- attribute syntax is not correct. It should be name: type
 * \- Category has a List&lt;Discussion Thread&gt; - but this type does not exist?

## User Interface Mockups and Storyboard (Satisfactory)
User Interface Mockup and Storyboard:
Diagram the layout of your main user interface and major dialogs, with comments describing the important elements. Also, provide one storyboard sequence for a non-trivial but coherent scenario of using your application, with transitions between different states of the user interface, caused by the user manipulating the controls or providing input. Enter this information in your team wiki.

 * \- there is only one mockup? Any activity shown in your storyboard should separately be part of your mockup. "Diagram the layout of your main user interface and major dialogs"
 * \- these should be part of your wiki. You need to state somewhere what scenario your storyboard illustrates
 * \+ the actual work done in the storyboard is nice. The mockups there look good
 * ~ a note for your UI: Android has a back button, so you don't need to include back/home buttons
 * \+ the storyboard includes actions and transitions

## Tool Use of Git/Wiki/Issues (Good)

 * \+ you used the issue tracker for project part 2 tasks
 * \- there wasn't much in git until very late in the project (all commits are on the 14th or 16th)
 * \+ wiki use was good
 * ~ you used the issue tracker for release planning, but in a weird way
 * \- most of the wiki/issue tracker use was by a single team member (kchow3)

## Glossary and Information Sources (Excellent)
Define any special terminology in the application domain (i.e., not programming terms). Provide a list of useful informational references or links to related or competitive products. Enter this information in your team wiki. Please clearly LICENSE your project.

 * \+ LICENSE is available in git repo
 * \+ glossary looks good. Some of the entries could probably be removed (eg. internet/WIFI) but generally quite good
 * \- the references section is pretty bare. No competitive/related products, just a single link
 * \- some terms from your use cases that should be defined are not. eg. What is a favorites folder?


## Overall mark
6 / 10

 * Requirements Specification (Good) 3/3
 * User Interface Mockups and Storyboard (Satisfactory) 1/2
 * OOA (Unsatisfactory) 0/2
 * Release Planning (Satisfactory) 0/1
 * Glossary and Information Sources (Excellent) 1/1
 * Tool Use of Git/Wiki/Issues (Good) 1/1

![project-part-2-rubric.png](project-part-2-rubric.png)

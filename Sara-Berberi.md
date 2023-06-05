# Week 2
**Task: Write the User Interface requirements, Dependability, and Availability requirements**

For the second week, I composed the User Interface, Dependability, and Availability Requirements. For the UI Requirements, I carefully read the functional requirements written by Anita and Amara, so our work could be synchronized. I also thought as a Student and used my imagination to think and form a model of requirements in my own mind, as to how I would want a real Library System to be. 

Furthermore, I divided the **UI** of our System into five main components: 
*   Registration Interface
*   Home page interface (books)
*   Student Interface
*   Librarian interface
*   Administrator interface
 
The Registration Interface allows students to create accounts by entering personal information and a password, while the Log-In process permits all users to access their accounts by entering their email and password. The Home Page Interface displays books in a user-friendly manner with different search and display options, while the Student Interface offers additional features such as the ability to reserve or favorite books. The Librarian Interface allows librarians to manage book records and borrowers, while the Administrator Interface enables the manual registration of librarians and the management of book records.

Compared to the UI Requirements, the Dependability and Availability rubrics took less time to complete. In terms of **Dependability**, I made sure to mention that our system's functionalities depend mainly on Epoka's EIS System and a Database. As for the **Availability** of our System, I ensured to bring up that our System is available only if the device has internet access, at any geographical location, and at any time, except that some of the functionalities may vary in holidays based on Epoka's Official Calendar. 

# Week 3
**Task: Design the Activity diagrams for the Library System**

My first step in working on this task was to think of different scenarios and functionalities that could be presented in activity diagrams. The Activity diagrams suited me because I dealt with the UI Requirements before, and those helped me to form the needed scenarios quite easily. 
I came up with 12 different scenarios based on the main functionalities of the system, which generated 12 Activity Diagrams:

1.	Students can log in
2.	Students can sign Up 
3.	Students can search a book by typing, filter books by attributes, and see the books in the list or grid form
4.	Students can search and view a book by scrolling, add books to their favorites, save books
5.	Students can order books 
6.	Students can view and edit their personal information, their list of saved books, and favorites 
7.	The process of sending bug reports and feedback - Students can send reports, and librarians and administrators manage it
8.	The administrator can add a new Book
9.	The Administrator can edit and delete an existing book 
10.	The Administrator can manually register a Librarian
11.	The Librarian can manage book returns after a Student submits a book, the librarian can also view the borrowers' list
12.	The Librarian can view and edit personal information 

# Week 4
**Task: Activity Diagrams Improvements**

I reviewed the activity diagrams on behalf of our teacher’s instructions. Ms. Julia revised my work and advised me that the activity diagrams should have no system as a component because system is not an actor to be included, so I removed system from all of them and I drew the diagrams again. Another advice given to me was that every diagram should represent a single main functionality, and since I had a case that showed both the way the administrator edits or deletes books in one diagram, I had to make two different diagrams for each functionality, one for editing books and the other for deleting. Hence, from 12 diagrams now there are 13 activity diagrams. 
Finally Ms. Julia reviewed my work again and the diagrams were correct, so my work here is completed.


# Week 5
**Task: Sequence Diagrams**

My task was to create the sequence diagrams in collaboration with John Nase. We decided that our project should have 10 different scenarios for our library system, expressed in sequence diagrams. We divided the work in 2 parts, where my part was to implement the following diagrams: 

* Sequence Diagram for Book Ordering
* Sequence Diagram for Book Return Process
* Sequence Diagram for Adding a New Book to favorites
* Sequence Diagram for Adding a New Book
* Sequence Diagram for Editing , Deleting a Book.

# Week 6
**Task: Sequence Diagrams improvements**

This week our team had to revise the previous diagrams. Since every diagram type is aligned and dependent on one another's, we all reviewed our work and did changes where it was needed. On the fifth week, I dealt with sequence diagrams in collaboration with John, however Ms. Julia suggested us some changes, which were:

1. Removing the big database entity as a whole and instead using other entities like Book, Person or Order respectively based on each scenario, since it's more thoughtful and correct to represent in a diagram that the User actions are interacting with specific entities rather than the whole database.

2. Removing user action sentences like: "Click this" or "Do that" and using functions from the class diagrams to model the action instead. This change also caused Anita and Amara to make some additions in the Class Diagram since some methods were not associated. 

! NOTE: - In my diagrams I removed every user action sentences like the ones mentioned before, except for the diagram which models the "Student returns book" scenario, since there cannot be a method for the return action because the student can only return the book near the library at campus. 

3. Lastly we were also reminded to be cautious about our sequence diagrams being aligned and coherent with the other diagrams to prevent redundancy. 


# Week 7
**Task: User Scenarios and sequence Diagrams improvements**

This week my main task was to write user scenarios in collaboration with John, but I also applied some changes to the Sequence diagrams done last week due to professor Julia’s advice. 
For the user scenarios me and John first thought of some topics that would count as important user scenarios for our system and then we split the topics in half by writing a scenario for each topic. I tried to keep them as objective and clear as possible, to prevent ambiguity and to make the scenarios seem more professional.

For the sequence diagrams our professor suggested that there is no need for both database entity and class to be in the same diagram if they do the same thing, one is enough. We were also advised to remove the design patterns in sequences for better diagrams.

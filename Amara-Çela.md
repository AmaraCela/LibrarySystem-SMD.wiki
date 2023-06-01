# Week 2
During the second week, as a group leader I redefined the readme file, according to the changing requirements. Then, I proceeded to write the overview of the project. Also, I managed to clearly redefine and write down the functional requirements(the first 25 functional requirements). After having completed my tasks, I consulted with the other team members in order to coordinate and review my work, and then I got on to reviewing the work done by the other members, including the non-functional requirements and the product description.

# Week 3
During the third week, my work consisted on fully designing the data flow diagrams (DFD). While carefully considering the actual data flow for the library management system, I was able to : 
* Design DFD Level 0, in which I presented an overall view of the flow of data regarding the library management system as a whole. 
* Design DFD Level 1, in which I got into a more detailed display of the flow of data for the processes:
1. Available to students: View books, Order, Save to Favourites,  Leave feedback.
2. Available to librarians: View books, Manage orders, Receive feedback.
3. Available to administrators: View books, Update books, View statistics, Manage librarians, Receive feedback.
* Design DFD Level 2, diagram 1 in which I represented the data flow for the processes completed by the administrator: 
1. Update librarians: the data entered by the administrator flows to the database table "Librarians".
2. Update information: the new information of a specific book is updated in the database table "Books".
3. Delete book: the chosen book is deleted from the database. 
4. Add book: the data for the new book is entered in the database table "Books".
5. View statistics: the statistical data is retrieved from the database and shown in the administrator page.
* Design DFD Level 2, diagram 2 in which the processes available to students are represented along with the data flow that is sent to the other user categories: 
1. View books: the data about the books found on the system is retrieved from the database table "Books" and sent to the student, librarian and administrator page. 
2. Save book: When a student chooses the book to be saved, the specific book data is retrieved from table "Books", the data of the student who is saving the book is retrieved from the database table "Students", and this new data is placed in the "Favourites" table in the database.
3. Place order: When a student places an order, the specific book data is retrieved from table "Books", the data of the student who is ordering the book is retrieved from the database table "Students", and this new data is placed in the "Ordered books" table in the database.
4. Return book: When the book is returned by the student that borrowed it, the librarian marks the book as returned and this data is updated in the "Ordered books" table.
* Design DFD Level 2, diagram 3 in which the data flow for the processes of viewing and updating personal information of the users is represented: 
1. View profile: the data is retrieved from the respective database tables: student, librarian and administrator, and displayed in the profile page.
2. Modify information for students and administrator: the data is updated in the corresponding tables of the database. 
3. Modify information for librarians: librarians enter the new information and the request is sent to the administrator. With the administrator`s approval the updated information is entered in the "Librarians" table.

# Week 4

As the team leader, I have been responsible for keeping track of all the work done with the diagrams, as well as checking the overall consistency of them with the specifications. During this week, I have been closely supervising the relation between the diagrams and the requirements, by suggesting improvements when reasonable. The inconsistency between the naming of the Favourites table in the ERD and RS, and the naming of it in the data flow diagram was solved by editing the names on the former. 

# Week 5

During this week, my task was to collaborate with Anita in the designing of the class diagrams. The process was very challenging because it is crucial in the actual implementation of code, that can easily be achieved if the class diagrams are created correctly. A fundamental part of the process was also keeping in mind the design patterns, which play a major role in the security of the application, as well as to how easily and well the code can adapt to changes. The product of our work is quite satisfactory, and for my part I have : 
* Contributed on formulating the main concept which would correctly implement the previously set requirements. 
* Contributed on the implementation of several interfaces, including: Person, Staff, Notification, Query, LibraryItem. 
* Contributed on following several design patterns, including : Singleton, Builder. 
* Contributed on the creation of classes implementing the above - mentioned interfaces, including: all query classes, Administrator, Librarian, Student, Order, CreateOrder, Feedback, Database, Book, Magazine. 

# Week 6

My duty for this week was a follow - up of the work I have previously done regarding the class diagrams. After all the other diagrams were finished (the sequence and the collaboration ones), it was brought to our attention that several minor changes had to be done. Therefore the improvements Anita and I made were: 

* Removing the duplicate implementation of abstract methods of interfaces to the subclasses that extend form them, which we had done so just to signify their implementation. 
* Adding some methods to the classes that represent entities, which then call queries that perform the accurate action on the database. Previously our idea had been that the queries are executed on detection of particular user input.

Overall, our work seems to have gone some steps closer to the actual implementation of code, by also keeping in mind the design patterns. 

# Week 7
During this week, because of it being the final one and because I have the role of the team leader, I had several tasks: 

* One of my tasks was to finalize the usage of the design patterns on the class diagram that Anita and I have been working on during the past two weeks. Other than defining the design patterns, I also contributed to illustrating the principles of OOP as they are found in our project, with concrete cases.

* Also, I was responsible for writing the extended use cases for the following: student log in, student order item, student save item, student search item, send feedback, student view profile, student edit profile. 

* As team leader, I have been responsible for rechecking previous work, looking for inconsistencies or cases in which better qualifications would be needed. I finalized the entire documentation in the required format, adding the work done by us during the previous weeks.  


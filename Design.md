[UML Diagram](https://www.lucidchart.com/invitations/accept/4ee42d1f-f546-4296-af66-df3cbdd9d031)

This application allows users to create groups and expenses within the group. The program will divide the expenses among the group. Users will be able to remind the other members of the group that a payment is due through email or text.

Expense: the total amount of money that a member pays for the group. The program distributes this amount among the  group members which results in the Payment Due.

Payment Due: the individual amount each group member owes another group member.

User roles:

System Administrator: has complete access and is able to perform any CRUD operations on the database.

Person: represents an end-user which includes anonymous users and registered users.

Registered users: can be group administrators and group members. 

Group Administrators: are the creators of the group and can add or delete users.

Group Members: are added to the group.



[Sequence Diagram](https://www.lucidchart.com/invitations/accept/b7255f65-4576-4593-b063-5ee1cf9082c9)

This diagram displays different user roles (registered users and anonymous users) and their interactions with the domain objects, database, and API. Registered users can create groups, add members, and send reminders. Both registered and anonymous users can request group and expense information.
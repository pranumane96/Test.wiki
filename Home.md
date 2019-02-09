## Review of Group 2's Proposal for the University Motor Pool
Group 2 members have done a great job on their proposal.
The entity classes and attributes are well thought of, and especially details about every attribute, their description, data-type gives a clearer understanding of their proposal.
The information system includes answers to o0ccurence of every possible scenario to the appropriate classes and the relationships and ensure smooth functioning of this Motor Pool system.

However, I believe a few additions and deletions will make this system full-proof, and here are some I think would do the job:
#### Driver's license number as the ID
In the Motor Vehicle Record (MVR) Release and Information Form class, instead of driver information, if you keep Driver's License number as on of the attributes it'd be helpful in two ways:
* It can serve as a primary key for the table
* It can serve as a foreign key for the Driver's table. That way you can pull out all the information related to th driver from the driver's table using this as a key

This leads to my next suggestion.
#### More attributes in Driver's class
* Years of driving experience can be added to the attribute list. It'll help in the background check of the driver before alotting him a car.
* No of at-fault accidents

#### Keeping all types of driver as one class
I notice that passenger van driver and normal driver are counted as separate classes.
Apart from the types of trainings both type of drivers go through, I can't spot any major difference between the two.
My suggestion would be to make them as one class and introduce a few attributes to differentiate between them:
* Driver_Type (text): Passenger van/normal
* Training (text): Training they underwent

#### Training Result as an attribute
Instead of having training result as a class, it could be included in the driver class as an attribute.
When the driver is not a passenger van driver, the column can be empty.
I think that this would give you the space to put another class that you must have thought of but couldn't because of the constraints on total entity classes and relationships for the assignment.

Apart from this, I think that the team has done a good job of including all the necessary classes and attributes. Hoping you'll find these suggestions helpful to incorporate in your existing system.

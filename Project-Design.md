# Classes
 
#### Class Name : Movie
******Properties :******
- Int : ID
- String : Name
- Double : Rating Score
- Int : Total User Ratings
- String : Genre

******Methods :******
- Void : Update User Rating ( Rating )
 
#### Class Name : User
******Properties :******
- Int : ID
- Movie Array : Liked Movies
- Movie Array : Disliked Movies
- Movie Array : Rated Movies
- String Array : Favorite Genres

******Methods :******
- Void : Remove Liked Movie ( Movie )
- Void : Add Liked Movie ( Movie )
- Void : Add Disliked Movie ( Movie )
- Void : Remove Disliked Movie ( Movie)
- Void : Add Genre ( String )
- Void : Remove Genre ( String )
 
#### Class Name : Rating
******Properties :******
- User : User ID
- Movie : Movie ID
- Double : Rating

******Methods :******
 
#### Class Name : Recommender
******Properties :******

******Methods :******
	Movie : Recommend Movie ( User )
 
#### Class Name : Database
******Properties :******
- Movie Array : All Movies
******Methods :******
- Movie Array : Search Movies By Name
- Movie Array : Search Movie By Genre
- Void : Add Movie ( Movie )
- Void : Remove Movie ( Move )
- Void : Add User ( User )
- Void : Remove User ( User )
 
#### Class Name : Driver / Main / Interface / Menu
******Methods :******
- Void : Display Interface / Menu
- Void : Quit / Close Interface
- Database : Create Database
- Movie : Create New Movie
- User : Create New User
 
#### Util Functions
******Function : Sort******
- Sort Username
- Sort Movie Name
- Sort Movie Rating Score
- Sort Movie Rating Amount
 
******Function : Search******
- Search Username
- Search Movie Name
- Search Genre
 
******Data Structures :****** ( These could be useful data structures to keep our data organized, and it seems to required for the project )

- Hashtable / Hash-Map
- Linked Lists
- Queue / Stacks
 
 
******Test Functions :****** ( These are functions used to test our classes and their methods ) 
 
******Comments :****** (Feel free to add any comments you want)
 

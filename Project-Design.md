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

## Data Structure and algorithm

1. Read movies file where
    - Storage Type
        - MovieId : int
        - MovieName : string
    - Storage DS
        - HashTable<int, string> called **movieInfo**
    - Requirements
        - FileReader: readFile(filename) - reads file line by line
        - HashTable: We will need to implement our own HashTable DS which will expose put, remove, get functions
2. Read ratings file where
    - Storage Type
        - UserId: int
        - MovieRating is a class: {MovieId: int, Rating: int}
    - Storage DS
        - HashTable<int, List<MovieRating>> called **ratingInfo**
    - Requirements
        - Same as 1 i.e. FileReader and HashTable 
        - MovieRating class
        - LinkedList where we will store all the movies as a list rated by the user. Our LinkedList should support adding a new entry, deleting an entry and searching.

3. Once we have the files read we need to let users performs functions on it. We will allow the following functions on ratingInfo
    - Add new rating: This will just create a new MovieRating class and add a new entry in ratingInfo hashtable to the rating list of user.
    - Delete an existing rating: For the rating to be deleted for an user we will look up use in the HashTable and then the move in the list of ratings and delete it.
    - Update is same as delete just that once we find we don't delete just update the record. 

4. We will support the following operation on the movieInfo
    - Add a new movie: When we add we should go through all existing movie and check if the movie name does not already exists. If it doesn't then we increment the last given id with 1 and then add it to our hashtable.
    - Delete a movie: When someone wants to delete a movie. We will go through our movieInfo hahstable and find it and then delete it. One problem here is that when we delete a movie we also need to delete all the ratings for the movie from the ratingInfo. So we should also maintain another HashTable<MovieId, List<UserId>> this will allow use to know that for a movie being deleted which are the users who have rated it and then with those userId we can look into the ratingInfo table and delete.

5. Recommending movie: One requirement is also to recommend movie. To recommend movies we should keep an average rating of all the movies and this rating is recalculated when a new user rating is added. So we should make a MovieDetails class which will be like MovieDetail {movieId: int, movieName: string, avgRating: double} and the movieInfo hashtable from point 1 here will change to HashTable<movieId, MovieDetails>
To know highest rated movies we will add all movies to a data structure called [Heap](https://www.tutorialspoint.com/data_structures_algorithms/heap_data_structure.htm) which will keep things sorted for us. So when we are asked to recommend movie we start asking the heap to give us the highest rated movie and if user hasn't rated it we recommend it.

6. If user decided to close the program we write all the updated rating and movie information to file and starts with these information next time. 

Data structures which we will use : HashTable, LinkedList and Heap. (Three which is more than the required 2)

**Things needed:**
1. FileReader
2. FileWriter
3. LinkedList
4. HashTable
5. Heap
6. Classes: MovieDetail, MovieRating etc.
7. main method / Menu class






 

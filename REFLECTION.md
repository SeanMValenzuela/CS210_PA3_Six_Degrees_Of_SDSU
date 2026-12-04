# Reflection Questions
### 1. The [] trap. indexOf uses count and at. Say someone changed it to return index_[name];. What would your program do when a user types a name that is not in the network? Be specific about what happens to index_.
If someone changed indexOf to instead return index_[name] and a user types a name that is not in the network, indexOf would return the value 0 instead of -1.
This is because index_[] is defined to insert a default-constructed value when the key passed through is missing, and the default for the type int is 0.
In turn, the size of index_ will increase by one every time a new unknown name is looked up, due to that creation of a default value.
This would cause problems in my program as checks for unknown names, such as in degreesOfSeparation and suggestFriends, rely on indexOf returning -1, meaning they would go undetected due to their indexes being 0 instead.
It would also cause the program to treat the unknown person as the original person in vertex 0, as vertex 0 already existed in the first place.

### 2. Two shortest paths. Kai and Nia have two different shortest paths in the sample network. Which one does your program print? Explain why, using what you know about addEdge and BFS.
The path between Kai and Nia that the program prints is "Kai -> Luz -> Milo -> Nia". 
This is because addEdge is responsible for building chains during loading, as it handles adding friendships, adding the new connection to the front of both vertex chains.
When walking through the chain order, BFS will prioritize vertices in the order they were added to the queue, and then process them with the first-in, first-out property in mind.
This means BFS will make the path from one vertex to another run through the more recently added neighbors first.
For example, the friendship between Jade and Kai comes before Kai and Luz, so due to front insertion, Luz is ahead of Jade in Kai's chain.
But the Jade path does not print despite Luz and Jade both being friends with Milo as BFS makes Milo's parent Luz as it processes Luz first.

### 3. BFS or DFS. Why does degrees of separation use BFS and not DFS? Describe a network where DFS would print a longer path.
Degrees of separation uses BFS and not DFS, as BFS will guarantee to return the shortest path between two vertices, while DFS does not, making it the optimal choice when identifying how two vertices are connected.
This is because BFS traverses level by level, while DFS traverses branch by branch, meaning BFS will reach everyone one step away before those two steps away, while DFS will go down as far as it can first before trying to reach the desired vertex.
A network where DFS would print a longer path would be one where the target is reachable through two paths, one long route and one short one, and DFS takes the long route first due to its position in the chain order, so it explores it first.
For a more specific example, take the path A-B, B-C, and A-C. 
If B comes first in A's chain, DFS will go A->B->C, while BFS will go A->C.

### 4. Big O. With V people and E friendships, what is the Big O of one call to degreesOfSeparation? Your load looks up two names in index_ for every FRIENDS line. With P people and F friendships, what is the Big O of load on average? What would it be if every name landed in the same bucket?
With V people and E friendships, the Big O of one call to degreesOfSeparation is O(V+E).
This is because degreesOfSeparation has two calls to indexOf, which are each in constant time.
Then, it calls BFS, which enqueues and dequeues each person at most once, making that O(V), and walks their chain once, with the chains holding 2E entries as each friendship is stored twice, making that O(E) and altogether, O(V+E).
After that, printing the entire path from parent back to the start takes at most V steps, making that O(V).
Finally, resetting both dist and parent are both in constant time as MAX_PEOPLE is set to 100, making that O(1).
Adding all of that together, we get a final Big O of O(V+E).

With P people and F friendships, the Big O of load on average is O(P+F).
First, load tries to open the file passed through, which is O(1).
Then, it checks if a person is already in the network, which runs in constant time O(1) as it simply checks whether or not the index of a given name is equal to -1, with -1 signifying its nonexistence.
The index is constant time as indexOf does a hash-table lookup in index_, which is known as O(1) on average.
Similarly, for checking if either name is in the network for a specific friendship, it uses the indexes of each given person and checks whether or not the indexes are equal to -1.
When determining if a friendship is considered "bad", the program simply checks if the two names at hand are equal and calls hasEdge.
hasEdge walks one person's friend chain, so it is fast when people have few friends, which is true in this network, making us treat it as constant time.
Finally, when checking if a line is valid through the starting keyword, that is also O(1).
By taking in consideration the fact that there are P people lines and F friendship lines in a given file, this means an O(1) run time will either run in O(P) time for the PERSON lines or O(F) for the FRIENDS lines.
Adding them together, we get a final Big O of O(P+F).

If every name landed in the same bucket, a single lookup of a specific name would cost O(P).
Since load runs in O(P+F) time on average, this means the total Big O would be O(P^2+PF).

### 5. Double pointers. adj is a Node<int>**. In PA2, choices was a Scene<T>**. What is the same about them, and what is different? Why is adj sized to capacity and not to the number of friendships?
Both adj and choices are double pointers, meaning they both store the memory address of another pointer.
On the other hand, the two double pointers point to arrays of pointers to different objects, with adj pointing to an array of pointers to Node<int> objects, and choices pointing to an array of pointers to Scene<T> objects.
adj is sized to capacity and not to the number of friendships as the creation of an adjacency list relies on the number of vertices, not the number of friendships, with each index representing a vertex.
The friendships are instead stored as linked lists, as each adj[i] points to the head of a linked list containing its neighbors.

### 6. Your network. Describe your network in two or three sentences. Run all three questions on it. What did the program tell you that you did not expect?
My network consists of various musical artists, including some of my favorite bands and solo performers. 
I tried to connect all members of a given band to one another, but when it was not feasible due to the assignment's requirements, I simply connected people if they were similar genres or played similar instruments.

#### How are these people connected? (Degrees of separation)
Ex: Grian & Faye  
Path: Grian -> Hayley -> Mica -> Claire -> Faye

#### Who should this person meet next? (Friend suggestions)
Ex: Alejandra  
Friend suggestions for Alejandra:  
    Tom (2 mutual)

#### Which groups of people are connected to each other at all? (Friend groups)
Group 1 (8): Grian, Carlos, Curley, Hayley, Mica, Matthew, Claire, Faye  
Group 2 (7): Deego, Tom, Taylor, Zac, Alejandra, Paulina, Daniela

I found it interesting how two vastly different artists I didn't think would be connected at all could still be connected through several mutual connections. 
In a broader sense, it showed me how artists from different bands or backgrounds can still be linked through the music community.

# Hash Report
### Sample Network (sdsu_network.txt) :
Names: 17  
Buckets: 23  
Load factor: 0.73913  
Bucket 0: ## Ava Eli  
Bucket 1: # Dani  
Bucket 5: # Jade  
Bucket 6: # Ivan  
Bucket 7: # Milo  
Bucket 8: # Priya  
Bucket 9: # Luz  
Bucket 11: ## Cruz Kai  
Bucket 15: ### Ben Fatima Gus  
Bucket 17: # Nia  
Bucket 18: # Quinn  
Bucket 21: ## Hana Omar  
Longest chain: 3  

### My Network (my_network.txt):
Names: 15  
Buckets: 23  
Load factor: 0.652174  
Bucket 0: # Tom  
Bucket 2: # Mica  
Bucket 3: ## Grian Hayley  
Bucket 9: ## Curley Zac  
Bucket 10: ## Deego Alejandra  
Bucket 12: # Taylor  
Bucket 15: # Paulina  
Bucket 16: # Claire  
Bucket 19: # Carlos  
Bucket 20: # Faye  
Bucket 21: # Matthew  
Bucket 22: # Daniela  
Longest chain: 2  

#### Experiment
As seen in the file experiment_network.txt, it took nine additional PERSON lines from my original network (as seen in my_network.txt) for the number of buckets to change. 
Previously with fifteen PERSON lines, the number of buckets was twenty-three and the load factor was 0.652174.
With the addition of eight PERSON lines, the number of buckets was still twenty-three but the load factor was now exactly 1.0, as the number of names now equaled the number of buckets, so 23/23 = 1.
However, after the addition of an additional PERSON line (nine added in total now), the number of buckets finally changed, as it shot up to forty-seven and the load factor decreased to 0.510638.
Adding an additional name made a total of twenty-four names, being greater than the number of buckets, and causing the load factor to go over 1.0 (24/23 = 1.04347826087).
Because of this, rehashing must be done to the map in order to create a bigger bucket array, whose size is roughly double the old size, rounded to a prime.
Twenty-three doubled turns out to be 46 and the next prime available is 47, which ends up being the new number of buckets.
Then every name is moved into the new array, which costs O(n) once, but keeps chains short, essentially making lookups O(1) on average.

This project makes deliberate choices about data structures based on performance and algorithmic efficiency.

**# User Storage (Dictionary)**
Users are stored in a Python dictionary:
self.users = {}

**Time complexities:**

* Insert user → O(1)

* Lookup user by username → O(1) average

* Delete user → O(1)


**# Following Lists (Sets)**
Each user uses a set to manage followers:
self.following = set()

**Reason:**
Sets provide O(1) average membership checks:

* Check if A follows B → O(1)

* Add follower → O(1)

* Remove follower → O(1)


**# Post Storage (Lists)**
User posts stored as list:
self.posts = []

* Append post → O(1)

* Get last N posts → O(n)


**# Feed Generation Algorithm**

**Algorithm:**

`for each users followed by current users: 

   retrieve their posts

sort combined posts by timestamp descending

return top results`

**Complexity:**

* Post collection: O(f) where f = number of followed users

* Sorting: O(p log p) where p = total posts in feed
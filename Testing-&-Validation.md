A dedicated test file tests_social_network.py validates core functionality using Python’s unittest framework.

**Tests include:**

* user creation
* duplicate user rejection
* following relationships
* posting functionality
* feed ordering
* edge-case handling


Example: (python code)
def test_user_can_follow_other_user(self):
    sn = SocialNetwork()
    sn.add_user("alice")
    sn.add_user("bob")
    sn.follow("alice","bob")
    self.assertIn("bob", sn.users["alice"].following)


**Manual tests Performed:**

**Tests: **
Follow user
Duplicate user
Empty feed
Multiple posts
Unfollow

**Description**
Alice follows Bob
Add same user twice
User with no follows
Feed ordering
Stop following user


**Result**
Success
Rejected
Returns
Most recent first 
Works
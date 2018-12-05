Line 44 of linklist.h, cannot delete node.Reason for this was because 
i was trying to deleted a templated type i didn't initialize.

Line 89 of link.h. I get a exception error because my start doesn't have a pointer to
and doesn't point to anything.

a templated type could be used to create a synonym for another type. It makes the c++
libraries easier to make.

Most of the functions are working except when I insert it puts a circle to start the Binary Tree but doesn't insert a number. 
When i try to insert i get a exception error at line 34 (while the currentNode is not equal to nullptr then do this) reasons for this 
was because my currentNode was being initiliazed somewhere. Some where in the value at the start currentNode wasn't set to something it needed to be.
Another exception error was when i tried to find. In treeNode.h line 14 (int getData() {return m_value; }, somewhere here this was set to the 
nullptr or was nullptr.
Last Exception Error was in when I tried to remove a node. This was at line 15 TreeNode* getLeft() { return m_left; }.  Same as
the find this was a nullptr. Which means i might have not set my pointers correctly in the function.

cleaned up the code and added comments, removed commented out code, added more functionality to the battle ladder by tweaking the 
heros functions to decrement the value so a player can only use a attack a certain amount of times. so when the variable gets 
to zero wont be allowed to attack.  I made it print to the screen when the player miss.


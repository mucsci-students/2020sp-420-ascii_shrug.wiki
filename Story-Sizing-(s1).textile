// Add stories
As a      User
When I    Type “add X”
Then  I   X should be added to the state of the program.
SIZE: 3

As a      User
When I    Type "add X"
Then I    Should be able to successfully use "remove X"
SIZE: 1

As a      User
When I    Type “add X” where X already exists
Then I    Should be given an error message stating nothing occurred because an object X already exists in this state.
SIZE: 1

As a      User
When I    Type “add X” where X is an invalid name
Then  I   Should be given an error message stating that X is not a valid name for an object and what is a valid name.
SIZE: 1

// Remove Stories
As a       User
When I     Type “remove X”
Then  I    X should be removed from the state of the program.
SIZE: 2

As a       User
When I     Type "remove X"
Then I     Should be able to succesfully use "add X"
SIZE: 2

As a       User
When I     Type “remove X” where X does not exist
Then I     Should be given an error message stating you cannot remove an object that does not exist.
SIZE: 1

// Load&Save stories
As a      User 
When I    Type Load X
Then      X should show up as the last previously saved state
SIZE: 8

As a       User
When I     Type “load X” 
Then I     Should be able to modify the state of X.
SIZE: 8

As a       User
When I     Type “save X”
Then  I    X should contain the current state.
SIZE: 8

// Misc. Stories
As a     User
When I   Type "exit"
Then I   Should be given a y/n prompt asking if i'd like to save and specify a filename, then the program exits
SIZE: 3
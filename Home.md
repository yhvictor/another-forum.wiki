Welcome to the another-forum wiki!

# Sign in
## Send
+ user_id
+ md5(salt?)

## Return
+ status

# Login
## Send
+ md5(salt?)

## Return
+ status
+ token opt

# List threads
## Send
+ token opt
+ start opt
+ end opt

## Return
+ status
+ threads repeated
    + id
    + topic
    + user_id

# Enter thread
## Send
+ token opt
+ start opt
+ end opt

## Return
+ status
+ topic
+ content list
    + content
    + user_id

# New thread
## Send
+ token
+ topic
+ content

## Return
+ status
+ thread_id opt

# Reply thread
## Send
+ token
+ thread_id
+ content

## Return
+ status

 
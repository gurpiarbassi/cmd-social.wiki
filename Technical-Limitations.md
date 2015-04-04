The application has some technical limitations. When I was first designing this I thought to embed the Post's within the User document. However after considering the volume of posts that the user might have, I decided to split the Post's into its own collection. This is mainly because MongoDB has a limit on the Document size of 16MB.

This causes a problem now because we must persist to two different Mongo collections within the same transaction. MongoDB is only atomic at the document level so this is no help. In order to address the transaction management concern, 2-phase commit needs to be implemented.


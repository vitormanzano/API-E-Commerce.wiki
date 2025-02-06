## To do a most of things u need to create a person(user).

## What is the application flow?

<strong>Repository layer</strong>: Use the ORM prisma to get access to database and make the create/insert.

<strong>Services/Business</strong> layer: Here we verify the rules of our API, and hash the password to send a hashed password to database, here we use dependency injection to this layer not depende of any repository received.

<strong>Controller layer</strong>: Here we determine the type of request with zod, to verify if have all the parameters, use factory pattern to create the instance of the service layer and create the instance for the prisma repository, finally we send the status code and the body.
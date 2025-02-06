## To do a most of things u need to create a person(user).

## What is the application flow?

<strong>Repository layer</strong>: Uses the Prisma ORM to access the database and perform create/insert operations.

<strong>Services/Business layer</strong> : Here we verify the rules of our API, and hash the password before sending it to the database. We use dependency injection so this layer not depend of any repository received.

<strong>Controller layer</strong>: Here, we determine the type of request using zod, to verify if have all the parameters. We use factory pattern to create an instance of the service layer and create the instance for the Prisma repository. Finally, we send the status code and the body.
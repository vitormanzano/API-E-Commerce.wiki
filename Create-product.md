## Create a product

## What is the application flow?

<strong>Repository layer</strong>: To create a product we use the Prisma ORM using the function create for product.

<strong>Services/business layer</strong>: To create a product the user needs to exist and the quantity needs to be higher than 0.

<strong>Controller layer</strong>: Determine the type of request using zod if have all parameters, use factory pattern to create serviceCreate with Prisma repository. Finally, we send the status code and body.


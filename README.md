# Readme
This is a p2p stuff sharing & lending platform

## For reviewer

- Use test credentials (email: tester.landowner361@passinbox.com and password: tester1234)

  OR
  
  Create an account for the app by signing up with a full name, email and password. You will receive an OTP on the email. Please verify your email by entering the OTP in verify email page.
- After that you will be asked to create a profile for the application. Remember this is a mandatory step. So please create it before you proceed further.
- There is a very small catalogue in the deployed app version available in New Delhi, Amsterdam and Los Angeles. Other cities might return no items because no one has yet added any item in that city so you could be the first one. Please enter one of these locations (New Delhi, Amsterdam and Los Angeles) in search bar to see items. Even though the current catalogue is small, extensive testing can be performed by adding and finding items to rent.
- Currently, update profile dialog requires pincode input to be filled again via searching in the geoapify address autocomplete. If you just want to update bio or profile pic and not re enter the pincode, the server rejects and says pincode is required. Current solution is just to re enter the same pincode and select the address if you do not want to change it. It is happening **due to geoapify autocomplete component** because **it is not auto selecting the current user pincode from autocomplete** when the edit profile dialog opens.

![Homepage](./screenshots/home.png)

## Overview and Features

You can lend your items to people in your city for some cash and also rent items from people who are willing to lend their items. Just like you, they can rent from other people and lend their own items at the same time.

You can manage your owner profile, add your items for rent and charge money based on 3 tier pricing model i.e. daily, weekly and monthly.
A good example of 3 tier pricing can be, you can offer better deals for someone who is renting your item for long time by lowering your monthly price over daily or weekly price.

You can browse catalogues from across the world. You are staying in London temporarily for 2 weeks, browse the London catalogue by searching places search bar, rent the item for 2 weeks based on weekly price. Return it before you move to other place.

You have pagination on each page so that the server never overwhelms your browser with all the items in database.

You have live in app notifications where when a user messages you, you get the notification in realtime.

You also have a realtime chat feature for each approved request.

You on homepage as borrower by default see items (if available) from your saved location in profile.

You as a borrower can also negotiate on the pricing with the owner as each rental request you make has chat window attached to it. Note that you can only use this feature once your request is approved by the owner. Although you can send a one time message (optional) while requesting for an item, and it does not require any approval to reach the owner.

You as a borrower have a powerful item search bar (not to be confused with places search bar) that can find the item you are looking for by looking into the title and descripion of all the items available at the location. You also have various filters on the homepage that can help you scope the item you need based on category, ratings, pricing (lowest first, highest first) and timing (oldest first, newest first).

You as a borrower have a requests page where you can manage rental requests you made to other owner's items.

You as borrower can review the item as well as the owner on rental request completion.

You as owner are protected from unwanted spam mesaages and allow messages only to people you want your items to lend and negotiate.

You as owner can create a catalogue of items and share your profile will other people and communities.

You as owner have a request page where you can manage all the requests recieved by other borrowers e.g. you can approve, reject and complete a request. You can also message the borrower from that rental request.

You as owner can review the borrower when the rental request completes.

## Project Setup on Local Machine

- Nodejs and pnpm
  - Please ensure you have nodejs v26 and pnpm v12
- Clone the repo to your local filesystem
- Change the working directory to the cloned directory
- Open that working directory in a code editor
- Collect environment variables
  - Create a copy of .env.example file in your working directory and name it .env
  - Please look into env.example file simultaneosly while reading the following to get more clarity
  - Create a new postgres database on neon and add the env secrets. By default the neon database name is neondb. Please add that to database name env variable. If you choose a different name for database, add that.
  - Create neon better auth instance and add neon auth base url in .env. For cookie secret generate a 32 byte random secret and store it.
  - Create a public neon object storage bucket and store the AWS compatible secrets into .env.
  - Create neon realtime service and add the env variable in .env.
  - Store same AWS_ENDPOINT_URL_S3 value with s3 bucket name path in STORAGE_PUBLIC_URL env variable e.g. {s3_endpoint}/{bucket_name} and just Hostname of AWS_ENDPOINT_URL_S3 to IMAGE_HOSTNAME env variable. Hostname is the url without the https scheme and path i.e. https://example.com/users/1 hostname will be example.com
  - Create a project on geoapify and ad api key in the env variable.
- Run pnpm install in the working directory
- Run pnpm db:push command to create tables in database
- Build the project by runnning pnpm build command
- Start the project by running pnpm start command
- Visit localhost:3000 to see the app

## Tech Stack

- Nextjs 16
- React 19
- Tailwindcss 4
- Shadcn Components
- Neon Serverless PostgreSQL + Drizzle ORM
- Managed Neon Authentication
- Neon S3 compatible Object Storage
- Neon Realtime
- Geoapify Address Autocomplete
- Vercel Deployment

## Known Limitations

- For now you won't be able to see written Reviews for any of the entities i.e. items, owners and borrowers. Ratings for items work fine.
- Ratings for users i.e. Owner and Borrower, need revisit.
  - The user reviews need a reimplementation as there is no current way to differentiate between them. So current ratings you see in owner profile are combined ratings from owner reviews and borrower reviews for that profile.

## AI Help

- Find https://uppy.io/ (Uppy) – The open source JavaScript file uploader
- Find signup form bug, where the data was being posted to server as null (Reason: Missing name attributes in shadcn components)
- Understand different prettier configurations e.g. arrowParens
- Find fix for database push conflict between old neon auth tables and new project tables
- Generate item categories for such kind of project e.g. electronics, tools etc
- Find bug where table primary keys were not being auto generated
- Find the new way to pass schema into drizzle db client so that we get typesafe autocompletions
- Identify bugs in create item dialog form where category value and status value was not being sent to servers
- Find bug where random id is generated twice once for upload and another for url for same file
- Find syntax on how to coerce string inputs from forms to number in zod
- Find how to validate files in form data along with size
- Find out this shadcn compatible block (https://www.shadcn-ui-blocks.com/blocks/ecommerce/category-filters/filter-demo )
- Finding the navbar component and profile card components
- Generate a small code for querying search results using postgres full text (Reviewed multiple times before pushing to github)
- Find out nextjs conventional global error page
- Found solution to an error where i wrote handler functions in a server file and passed to client component i.e. Button in a server rendered page file, Solution is to move the Buttons in a client file and write the handlers in the client file itself so they are send to browser instead of staying on the server
- Find out how to write subqueries using drizzle orm and aggregation functions e.g. avg, sum.
  Understand error in filter page component where filter function resulted in an empty array making to get the first element undefined , used find function instead and made sure to get avgRating only when the result of find function is not undefined
- To find a solution to a problem where I was putting the confirm dialog inside the dropdown menu, when I clicked the button that was supposed to open the dialog, it did not. Solution was to hide the default trigger of dialogs in these situations and pass an open state to them and handle the open state using a custom trigger in this case inside the dropdown menu
- Find which icons (from phosphor icons) should be used for filters based on request status and items status e.g. CheckIcon for completed requests filter
- Disabled button do not generate events e.g. hover, pointer events, that is required to show a tooltip, ai gave a solution to wrap the disabled button inside a span element and then hovering over the disabled button will hover the span which will generate events to be passed to tooltip component to make it visible
- Learn about geoapify and how to extract data i.e. city and pincode from the openstreet map data
- Find out a react component provided by geoapify i.e @geoapify/react-geocoder-autocomplete
- Find out about the revalidatePath from nextjs cache and how it makes ui consistent with the db
- Understand that redirect in nextjs throws an error so it should be put outside try catch block
- Learn that onClick can also accept undefined as argument that is useful if conditional clicking of the button.
- Find out about how to preprocess a value before passing it to next chain of validation in zod, in my use case preprocess the category filter string into an array by splitting them by commas and then passing to array validation
- Find out how to support array of strings in search params in nuqs library
- Learn about learn about neon realtime nextjs documentation (https://neon.com/docs/realtime/examples/nextjs) by breaking down it into simple steps, create route handlers that provide sealed queries to browser, request sealed query on the component mount from the route, pass that sealedQuery along with refresh query function in useLiveQuery hook from neon realtime react that get refreshed sealed query with life of 60 seconds, getting the data and showing into a list form

## UI Screenshots

- Home page (For a user in Los Angeles)
  ![Homepage](./screenshots/home.png)
- Owner Profile Page for a user
  ![Owner Profile Page](./screenshots/owner-profile.png)
- Owner Empty Request Page
  ![Owner Empty Request Page](./screenshots/owner-empty-requests.png)
- Create Item Form
  ![Create item form](./screenshots/create-item-form.png)
- View Item Dialog with Request Form
  ![View Item Dialog](./screenshots/view-item-dialog.png)
- Borrower Request Page
  ![Borrower Request Page](./screenshots/borrower-request.png)
- Notification recieved by an user
  ![Notification](./screenshots/notification.png)
- An owner messaging a borrower
  ![Onwer messaging borrower](./screenshots/chat.png)

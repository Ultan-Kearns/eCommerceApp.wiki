# Project Architecture
This project was made using a MEAN(Mongo Express Angular Node) stack.  
## Pages
The project is comprised of the following pages: 
* About page - Talks about the fictional company emart
* Account page - Allows user to change account details
* Books page - Categories page containing books
* Cart page - Contains items user wants to purchase
* Deals page - Contains deals of the day
* Electronics page - Categories page for electronics
* Forgot page - Allows user to enter email then sends the password to email specified
* Homepage - Home page for project
* Login page - Allows user to login
* Outdoors page - categories page for outdoor goods
* Register page - Allows user to register for the site
* Sports Page - Categories page for sports
* Support page - Allows user to submit bugs about site

## Routing
The project uses angular routing to navigate the project pages. All pages that can be routed are defined in App-routing.module file, which defines the path to each file the user needs to access.  The application uses @angular/routing module to navigate to the pages in the project.  All the routes are defined in the Routes array.
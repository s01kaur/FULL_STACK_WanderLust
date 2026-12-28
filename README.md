WanderLust is a Node.js and Express web application for discovering, creating, editing, and reviewing travel accommodation listings. It follows an MVC-style structure and uses server-rendered EJS templates, MongoDB for persistence, Passport for local authentication, Cloudinary for listing-image storage, and Mapbox for geocoding and map display.

https://full-stack-wanderlust-ekis.onrender.com/listings
<img width="1878" height="957" alt="image" src="https://github.com/user-attachments/assets/a7fcc3dd-8d68-454a-9b67-f9f8cc7f2c60" />


Features
Listings
- View the available listings.
- Search listings using a keyword matched against the title, location, or country (case-insensitive).
- View an individual listing and its reviews.
- Create a listing after signing in.
- Edit or delete a listing only when the signed-in user owns it.
- Upload listing images to Cloudinary.
- Store listing location coordinates as GeoJSON and display a Mapbox map with a marker.
A listing contains a title, description, image information, price, location, country, reviews, owner, and geographic coordinates.

User accounts
- Register with a username, email address, and password.
- Log in using Passport's local username/password strategy.
- Log out.
- Maintain login sessions using Express Session and MongoDB session storage.
- Redirect a user to the page they originally attempted to access after logging in, where applicable.
Passwords are managed by passport-local-mongoose; the application does not store plain-text passwords in the user schema.

Reviews
- Add a review to a listing after signing in.
- Give a review a rating from 1 to 5 and a comment.
- Delete a review only when the signed-in user is its author.
- Automatically delete a listing's associated reviews when that listing is deleted through the Mongoose findOneAndDelete middleware.
User feedback and errors
- Display success and error flash messages.
- Validate listing and review request bodies with Joi.
- Handle unknown routes with a 404 error page and render application errors through a shared error template.

Technology Stack
1. Node.js ( JavaScript runtime )
2. Express ( Web server, middleware, and routing )
3. EJS ( Server-rendered page templates )
4. EJS-Mate ( EJS layout support )
5. MongoDB ( Persistent application data )
6. Mongoose ( MongoDB connection, schemas, and models )
7. Passport ( Authentication middleware )
8. passport-local ( Username/password authentication strategy )
9. passport-local-mongoose ( User registration and password handling )
10. express-session ( Session management )
11. connect-mongo ( Store sessions in MongoDB )
12. connect-flash ( One-time success and error messages )
13. Joi ( Server-side request validation )
14. method-override ( Support PUT and DELETE from HTML forms )
15. Multer ( Handle multipart image uploads )
16. Cloudinary ( Store uploaded listing images )
17. multer-storage-cloudinary-v2 ( Multer storage adapter for Cloudinary )
18. Mapbox SDK / Mapbox GL JS ( Geocoding and map display )
19. dotenv ( Load local environment variables )

How the application works
1. The browser sends a request to the Express application.
2. Express middleware parses request bodies, serves static files, manages sessions, initializes Passport, and makes flash messages and the current user available to EJS templates.
3. The request is routed to a router in routes/.
4. Route middleware checks authentication, ownership, and request validation when required.
5. A controller in controllers/ performs the application operation using the Mongoose models.
6. Mongoose reads or writes MongoDB documents.
7. EJS renders the resulting page, or the controller redirects to another route.

For listing creation, the submitted location is sent to Mapbox Geocoding to obtain geographic coordinates. The uploaded image is stored by Cloudinary's Multer storage adapter. The resulting image URL and filename, together with the listing data and GeoJSON geometry, are saved in MongoDB.

Validation and access control
Joi validation
schema.js defines two request schemas:
- Listing: requires a listing object with title, description, location, country, and a non-negative numeric price. The image field may be an empty string or null.
- Review: requires a review object with a comment and a numeric rating from 1 through 5.
The route middleware runs these validations before the relevant controller creates or updates data.
Authentication
isLoggedIn checks req.isAuthenticated(). If a user is not signed in, the middleware saves the originally requested URL in the session, displays a flash message, and redirects to /login.
Authorization
- isOwner checks whether the current user owns the listing before edit, update, and delete operations.
- isReviewAuthor checks whether the current user authored the review before deletion.
These checks are separate from authentication: being logged in does not by itself grant permission to modify another user's listing or review.

External services
MongoDB
Mongoose connects using ATLASDB_URL. The same database URL is passed to connect-mongo for session persistence.
Cloudinary
cloudConfig.js configures Cloudinary from the three CLOUD_* variables. Multer uses the Cloudinary storage adapter and stores listing images in the wanderlust_DEV folder. The configured accepted image formats are PNG, JPG, and JPEG.
Mapbox
The listing controller uses the Mapbox Geocoding SDK to forward-geocode the listing's location when a listing is created. The returned GeoJSON geometry is saved on the listing. The client-side public/js/map.js creates a Mapbox streets map, centers it on the listing coordinates, and adds a red marker and popup.

The map page also needs the Mapbox GL JS library, a browser-available mapToken, and listing data to be provided by the rendered page. Check the listing detail template and its script includes if the map does not appear.

Prerequisites
Install or obtain the following before starting:
- Node.js (the supplied package.json declares Node.js 24.18.0 under engines).
- npm.
- A MongoDB database. The application reads its connection string from ATLASDB_URL; a MongoDB Atlas database is suitable.
- A Cloudinary account for listing image uploads.
- A Mapbox access token for geocoding and map display.
One should have access to the credentials and configuration values for these services.

Installation and setup
1. Get the source code
Clone your repository or extract the project archive, then open a terminal in the project root (the directory containing package.json).
2. Install dependencies : npm install
3. 3. Configure environment variables
Create a .env file in the project root. Add the variables described in Environment variables.
4. Configure MongoDB
Create a MongoDB database and set ATLASDB_URL to its connection string. Ensure the database user has the required permissions and that your network/IP access settings allow the application to connect.
The application uses the same MongoDB URL for application data and the Mongo-backed session store.
5. Start the server
node app.js
The application listens on port 8080. Open:http://localhost:8080/listings

Environment variables
Create a .env file similar to the following
- ATLASDB_URL=mongodb+srv://<username>:<password>@<cluster>/<database>
- SECRET=replace_with_a_long_random_session_secret
- CLOUD_NAME=your_cloudinary_cloud_name
- CLOUD_API_KEY=your_cloudinary_api_key
- CLOUD_API_SECRET=your_cloudinary_api_secret
- MAP_TOKEN=your_mapbox_access_token

Running the application
From Project root
npm install
node app.js
Expected startup output includes a message that the server is listening on port 8080 and, after a successful database connection, Connected to MongoDB

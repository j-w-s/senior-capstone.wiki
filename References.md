# Libraries and Modules
The Angular Materials library, while comprehensive, does not offer everything we need to achieve our goals in the time allotted for development. Here are some alternative component libraries that could potentially enhance our project:

## Tailwind CSS and DaisyUI: 
Utility-first CSS frameworks that provide low-level utility classes for quickly creating custom, consistent components in HTML. They offer a highly customizable, responsive system with a focus on performance and developer experience. Daisy is built on Tailwind CSS and provides templates for custom components and bundled Tailwind style classes.
## Leaflet: 
An open-source JavaScript library for creating interactive and dynamic maps. It supports features such as beacons, markers, and tooltips, providing a robust solution for map-related functionality. 
## ApexCharts: 
The ideal drop-in solution for dynamic charting and widget management.
## Faker.js: 
Probably the best library for generating fake data for use with dynamic or static components.

***

# Setup
### First, clone the repository to your local machine. Open a terminal and navigate to the directory where you want to clone the repository. Then run the following command:
   `git clone https://github.com/j-w-s/senior-capstone.git`
### Navigate to the cloned repository's directory:
   `cd senior-capstone`
### Install the project dependencies. The repository uses npm (Node Package Manager) as its package manager. Run the following command to install the dependencies:
   `npm install`
### Now, open Visual Studio and select the local repository's folder to view it as a project.
### Once the project is open in Visual Studio, you can start the development server. In the terminal (accessed via View -> Terminal), run:
   `ng serve`

### The local development server can be found at http://localhost:4200/ . Any changes made in this environment will not be reflected in production. To deploy these changes, run the following command in the terminal:
    `firebase deploy`

***

# Data

### Schema

![image](https://github.com/j-w-s/senior-capstone/assets/69388380/7ddbb1da-0628-4c32-9c8f-da668b26945a)

Our schema consists of many different collections; Firestore is not a relational database and uses collections as opposed to tables. Unique identifiers are used to track users, animals, and other objects. Having said this, we are using Firestore relationally in practice.

Pointers to Collections as Lists of a Certain Type

![image](https://github.com/j-w-s/senior-capstone/assets/69388380/eb4e46ce-7673-49a4-a232-21cf895dbfb2)

![image](https://github.com/j-w-s/senior-capstone/assets/69388380/ab92a5bd-2bf7-4f53-a581-1c92a21bcd39)

Because we are using initializer data, it may be difficult to see why this is important to include. We created our schema in such a way that it could be easily integrated with Typescript model files:

![image](https://github.com/j-w-s/senior-capstone/assets/69388380/a8f0db47-f2fc-4c24-ba40-eb1fec61e1f8)

![image](https://github.com/j-w-s/senior-capstone/assets/69388380/20829855-ce73-4eb4-9f80-94ae98b6edaa)

The bountiesList variable is a list of objects of type Bounty. In Firestore, we use a list of pointers to the Bounty collection's relevant items.

Relating Items by ID

![image](https://github.com/j-w-s/senior-capstone/assets/69388380/304375af-bbd5-4f8d-aa1d-28c60f9195da)

Suppose that any one user has several other files associated with him or her. If this is the case, these other objects have properties containing their owner userId for querying. Take, for example, this user's userId 1234567. If you wanted to find other objects owned by this user (or vice versa -- find the user from an object), you can query the targeted collection of items and filter by userId.

Using Interfaces Dynamically

`his.userService.getUser('userId').subscribe((user: User) => {
 this.user = user;
});`

Here, we're creating a subscription to the getUser service function and casting the returned object (user) to the User interface type automatically. It's important to remember that observables represent a stream of data associated with other objects, so this is not exclusive to a return of just one object. Every object passed through the observable could be cast to this type. It depends on the return value of the observable.

### Firestore

Data imported or exported to Firestore using an interface conversion as well.

`import { firestore } from "firebase-admin";

const converter = <T>() => ({
 toFirestore: (data: T) => data,
 fromFirestore: (snap: FirebaseFirestore.QueryDocumentSnapshot) => snap.data() as T
});

...

const animals = firestore().collection('Animal').withConverter(converter<Animal>());

...
animals.get().then((querySnapshot) => {
 const animalsData: Animal[] = [];
 querySnapshot.forEach((doc) => {
    animalsData.push(doc.data());
 });
});`


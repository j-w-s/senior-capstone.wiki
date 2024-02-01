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

`this.userService.getUser('userId').subscribe((user: User) => {
 this.user = user;
});`

Here, we're creating a subscription to the getUser service function and casting the returned object (user) to the User interface type automatically. It's important to remember that observables represent a stream of data associated with other objects, so this is not exclusive to a return of just one object. Every object passed through the observable could be cast to this type. It depends on the return value of the observable.

### Firestore

Data imported or exported to Firestore using an interface conversion as well.

import { firestore } from "firebase-admin";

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
});

## Demo Data

Faker.js is a great library for generating random values for various types of data. Full documentation for its generators can be found here: https://fakerjs.dev/api/.

Animal Data Example

interface Animal {
  animalId: string;
  owner?: string;
  animalType?: string;
  animalBreed?: string[];
  animalName?: string;
  animalWeight: number;
  animalSex: string;
  temperament: string[];
  about: string;
  images: string[];
  primaryImage: number;
  location: string;
  zipCode: number;
  adoptionStatus: number;
  dateOfBirth?: Date;
  color?: string;
  vaccinationStatus?: boolean;
}
export default Animal;

Above is an interface for our Animal data type corresponding to the entires for the Animal collection in our Firestore Cloud database. You can see that all fields are not necessarily required (indicated by the ? preceding the assignment of the variable's type), but for the sake of this example, we will be generating values for all of these fields according to their types.

// BehaviorSubject that holds an array of Animal objects
// Initialized with an empty array
private animalsSubject = new BehaviorSubject<Animal[]>([]);

// BehaviorSubject that holds an Animal object or null
// Initialized with null
private selectedAnimalSource = new BehaviorSubject<Animal | null>(null);
...
// Function to create an animal document in Firestore collection named 'Animal'
createAnimal(animal: Animal): Promise<DocumentReference<Animal>> {
 // Add the animal object to the 'Animal' collection in Firestore
 return this.firestore.collection<Animal>('Animal').add(animal);
 // NOTE: <Animal> here is an interface denoting the type of 
}

// Async function to seed animals into Firestore
async seedAnimals(): Promise<void> {
 // Loop 30 times to create 30 animal documents
 for (let i = 0; i < 30; i++) {
    // Define an animal object with randomly generated data
    const animal: Animal = {
      animalId: faker.datatype.uuid(), // Unique ID for the animal
      owner: faker.name.firstName() + faker.name.lastName(), // Owner's full name
      animalType: faker.animal.type(), // Random animal type
      animalBreed: faker.random.words(3).split(' '), // Random animal breed
      animalName: faker.name.lastName(), // Random animal name
      animalWeight: faker.datatype.number(), // Random weight
      animalSex: faker.name.gender(), // Random gender
      temperament: faker.random.words(3).split(' '), // Random temperament
      about: faker.lorem.paragraph(), // Random description
      images: [faker.image.avatar(), faker.image.avatar(), faker.image.avatar()], // Array of avatar URLs
      primaryImage: 0, // Index of primary image
      location: faker.address.city(), // Random city
      zipCode: parseInt(faker.address.zipCode()), // Random ZIP code
      adoptionStatus: faker.datatype.number(), // Random adoption status
      dateOfBirth: faker.date.past(), // Random past date
      color: faker.color.human(), // Random human-readable color
      vaccinationStatus: faker.datatype.boolean(), // Random boolean value indicating vaccination status
    };
    // Create the animal document in Firestore
    await this.createAnimal(animal);
 }
}

Here, we're creating 30 new animal objects of type Animal. After the creation of each new animal object, we call the asynchronous createAnimal funtion (it returns a promise we await in the seeding function). There, we use attempt to add to the Animal collection our animal object, which is typecast to the <Animal> interface again (for consistency).

## Observables and Behavior Subjects

Observable: An Observable is a stream of events or information that arrives over time. Because of this, you know that at the moment in time you receive a notification from an observable stream, the information exposed by that notification is correct for that moment in time. This flow of data is dynamic and updates in real time.

BehaviorSubject: A BehaviorSubject is a special kind of subject/observable. The key difference between a BehaviorSubject and a regular Observable is that a BehaviorSubject requires an initial value and emits its current value to new subscribers. This makes it useful for storing the current state of data, such as user input, form fields, UI state, etc.

***

# Data Flow

### Firebase and Angular

You can think of data interactions between Angular and Firebase as a messaging relay. Your Angular application sends a message (request) to Firebase, asking for data or permission to save new data. Firebase then responds with the requested data or a confirmation that the new data was saved. The message travels from your Angular application to Firebase and back again. This connection stays open and allows for real-time updates. In this way, you are not directly interacting with Firebase, but instead utilizing APIs to create requests that Firebase must respond to; these responses require appropriate handling.

When dealing with Firebase data in Angular, you typically use Observables to listen for changes in the Firebase database. Whenever data changes in Firebase, the Observable emits a new value. You may also use promise resolution for this; a promise represents a single eventual value, which can either be resolved or rejected depending on certain criteria. Something important to note is that the AngularFire API uses Observables rather than Promises.

### Data Across Components

Services are the primary way by which data variables across different components, especially without reducing performance with unnecessary API calls. Import your service into your component, declare it as a private variable in your component's constructor, and reference the service's variable for cross-component tracking.

Example
```typescript
import { Injectable } from '@angular/core';
import { BehaviorSubject } from 'rxjs';

@Injectable()
export class UserService {
 private user$ = new BehaviorSubject<any>({});
 selectedUser$ = this.user$.asObservable();

 setUser(user: User) {
 this.user$.next(user);
 }
}

...

import { Component, OnInit } from '@angular/core';
import { UserService } from './user.service';

@Component({
 selector: 'app-example',
 templateUrl: './example.component.html',
 styleUrls: ['./example.component.css']
})
export class ExampleComponent implements OnInit {
 user: User;

 constructor(private userService: UserService) { }

 ngOnInit(): void {
   this.userService.selectedUser$.subscribe((user: User) => {
     this.user = user;
   });
 }
}
```
Note that we subscribe here to the observable selectedUser of the behavior subject user to get updates on our target.

In Angular, lifecycle hooks are special methods that get called at specific points in the lifecycle of a component. When working with Observables, these hooks can be used to control when you subscribe and unsubscribe from them. These are crucial for handling data that is used to populate components; you need to make sure the data is there prior to rendering the component. Sometimes, this means that the initialization of your component is to be completed later in its lifecycle. Other times, it means that a new subscription must be made, pending changes to a variable bound to your component. Different lifecycle hooks are available to overcome this.

Example with OnInIt
```typescript
ngOnInit(): void {
 this.userService.selectedUser$.subscribe((user: User) => {
   this.user = user;
 });
}
```
Example with OnChanges
```typescript
ngOnChanges(changes: SimpleChanges): void {
 if (changes.user && !changes.user.firstChange) {
  this.userService.selectedUser$.subscribe((user: User) => {
    this.user = user;
  });
 }
}
```
Example with AfterViewInIt
```typescript
ngAfterViewInit(): void {
  this.subscription = this.userService.selectedUser$.subscribe((user: User) => {
    this.user = user;
  });
 }
```
## Custom APIs

In order to interact with the Firestore Cloud database from our web application, we have to create APIs. In order to re-use these APIs wherever they may be needed, we can wrap them inside Angular services. As mentioned before, services are crucial for sharing data across components.
Fortunately, Firebase does a lot of the hard work for us -- we can wrap their APIs inside ours. Documentation for the full list of these can be found online; below are notable ones.
Adding Data: Use the add method to create a new document in a collection.
```typescript
this.firestore.collection('collectionName', ref => ref.orderBy('fieldName')).add({ field1: 'value1', field2: 'value2' })
```
Reading Data: Use the valueChanges method to retrieve data from a collection or document.
```typescript
this.firestore.collection('collectionName').valueChanges();
this.firestore.collection('collectionName').doc('documentId').valueChanges();
```
Updating Data: Use the update method to update data in a document.
```typescript
this.firestore.collection('collectionName').doc('documentId').update({ field1: 'newValue1', field2: 'newValue2' });
```
Deleting Data: Use the delete method to delete a document.
```typescript
this.firestore.collection('collectionName').doc('documentId').delete();
```
Listening for Changes: Use the snapshotChanges method to listen for real-time updates.
```typescript
this.firestore.collection('collectionName').snapshotChanges();
```
Querying Data: Use various query methods like where, limit, startAt, and endAt to filter and sort data.
```typescript
this.firestore.collection('collectionName', ref => ref.where('fieldName', '==', 'value').limit(1)).snapshotChanges();
```
Transactions: Use the runTransaction method to perform atomic operations.
```typescript
this.firestore.runTransaction(transaction => { /* transaction code */ });
```
Note that these methods return Observables. You can subscribe to these Observables to handle the data returned from Firestore.

Animals Service Example
```typescript
// This function retrieves all animals from the 'Animal' collection in Firestore.
// It returns an Observable of the Animal array.
// Whenever the data changes in Firestore, the Observable emits a new value with the updated data.
getAnimals(): Observable<Animal[]> {
   return this.firestore.collection<Animal>('Animal').valueChanges().pipe(
     // The tap operator is used here to push the retrieved animals into the animalsSubject stream whenever they change.
     tap((animals: Animal[]) => {
       this.animalsSubject.next(animals);
     })
   );
}

// This function retrieves a specific animal by its ID from the 'Animal' collection in Firestore.
// It returns an Observable of the Animal object.
// If no animal is found with the given ID, it throws an error.
getAnimalById(id: string): Observable<Animal> {
   return this.firestore.collection<Animal>('Animal').doc(id).valueChanges().pipe(
     // The switchMap operator is used here to transform the emissions from the Observable.
     // If no animal is found, it throws an error. Otherwise, it returns an Observable of the animal.
     switchMap((animal: Animal | undefined) => {
       if (!animal) {
         throw new Error(`No animal found with id ${id}`);
       }
       return of(animal);
     })
   );
}

// This function selects a specific animal by its ID from the 'Animal' collection in Firestore.
// It doesn't return anything but triggers a side effect through the selectedAnimalSource Subject whenever the data changes in Firestore.
selectAnimal(id: string): void {
   this.firestore.collection<Animal>('Animal').doc(id).valueChanges().pipe(
     // The switchMap operator is used here to transform the emissions from the Observable.
     // If no animal is found, it returns an Observable of null. Otherwise, it returns an Observable of the animal.
     switchMap((animal: Animal | undefined) => {
       if (!animal) {
         return of(null);
       }
       return of(animal);
     })
   ).subscribe((animal: Animal | null) => {
     // The subscribed function pushes the selected animal into the selectedAnimalSource stream.
     this.selectedAnimalSource.next(animal);
   });
}
```
# Modular Design with Components

![image](https://github.com/j-w-s/senior-capstone/assets/69388380/c6424ab1-f293-410c-a71c-8c79e77a51aa)

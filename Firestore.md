Firestore is the database used for the app. Luckily this is not a very read heavy app so this should scale pretty well. It's not read heavy since the user is at most reading two documents (current workout document and user document) unless they are just screwing around in the app. From what I have read a lot of people get hit hard on the pricing if they are reading thousands of documents at a time since you get charged for each document read.

I implemented what I called "optimized reads" which means that the app itself can read directly from firebase instead of hitting the API. This made a huge difference since cold starts are basically irrelevant now. The normative use case of the app is loading up the app (read two documents) and then updating the workout in the background. Since the workout is updated in the background the user will not see any cold start.

In order to provide security for these optimized reads I implemented rules in firebase that only allow a user to read their own data. I disabled writing since I think that even with rules in place that feels like handing a chimp a loaded machine gun. The only exception I made to that was updating the firebaseMessagingToken field since that runs every time the app opens at figured that would introduce an unnecessary number of API calls to update just one field.

Below are the rules:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId}/{documents=**} {
      allow read: if request.auth != null && request.auth.uid == userId
      allow write: if false
      allow update: if (request.auth != null && request.auth.uid == userId && request.resource.data.diff(resource.data).affectedKeys().hasOnly(['firebaseMessagingToken']))
    }
    match /workouts/{document}/{documents=**} {
      allow read: if request.auth != null && request.auth.uid == resource.data.creatorId
      allow write: if false
    }
    match /receivedWorkouts/{document}/{documents=**} {
      allow read: if request.auth != null && request.auth.uid == resource.data.recipientId
      allow write: if false
    }
  }
}

```

I currently do not have patching tools in place since I have yet to need to patch the data.
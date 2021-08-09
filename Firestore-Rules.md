```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if false;
    }
    
    match /users/{userId} {
    	allow read, write: if isOwner(userId);
    }
    
    match /domain/{document=**} {
    	allow read: if true;
    }
    
    match /games/{document=**} {
    	allow read: if isAuthenticated();
    }
    
    match /games/{game} {
      allow create: if isAuthenticated();
      allow update: if isOwner(get(/databases/$(database)/documents/games/$(game)).data.ownerId) || (request.resource.data.diff(resource.data).affectedKeys().hasOnly(['session']) && request.resource.data.session.diff(resource.data.session).affectedKeys().hasOnly(['users', 'votes']));
      allow delete: if isOwner(get(/databases/$(database)/documents/games/$(game)).data.ownerId);
    }
    
    function isAuthenticated() {
    	return request.auth != null && exists(/databases/$(database)/documents/users/$(request.auth.uid));
    }
    
    function isOwner(userId) {
    	return request.auth != null && request.auth.uid == userId;
    }
  }
}
```

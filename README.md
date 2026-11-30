# Ruhul Leather Fabrication

A starter project for a multi-device factory khata system.

## Access model
- **Owner**: full access to one factory.
- **Second owner phone**: gets owner access only after the primary owner creates a one-time owner invitation code and the second phone redeems it.
- **Employee**: can read only records assigned to that employee. Employees cannot read other employees' records or edit official records.
- Employee secret codes are created by an owner and redeemed through a server function. They are not queried from the browser.

## Important
This is a secure starter scaffold, not a deployed service. It needs a Firebase project and deployment before multi-phone login/sync works. Do not put service-account keys in `public/` or GitHub.

## Setup
1. Create a Firebase project at https://console.firebase.google.com
2. Enable **Authentication → Email/Password**.
3. Create a Firestore database.
4. Install Node.js 20+ and Firebase CLI:
   `npm install -g firebase-tools`
5. In this project folder run:
   `firebase login`
   `firebase use --add`
6. Copy `public/firebase-config.example.js` to `public/firebase-config.js` and fill in your Firebase web app config. This web config is not a secret, but Firestore rules and Functions provide the security.
7. Install function dependencies:
   `cd functions && npm install && cd ..`
8. Deploy:
   `firebase deploy --only firestore:rules,functions,hosting`
9. For local preview:
   `firebase emulators:start`

## First owner
The first owner creates an account with email and password in the app. The `bootstrapOwner` function creates their factory workspace. Only the first owner bootstrap is allowed per Firebase project; use a dedicated Firebase project for this app.

## Typical workflow
1. First owner signs up and creates factory.
2. Owner opens **Owner devices** and creates a one-time invite.
3. On the second phone, sign in with its own email/password and redeem that invite. It becomes another owner of the same factory.
4. Owner adds each karigor with name and optional photo URL, then creates a one-time employee access code.
5. Employee signs in on their phone using the factory code and employee code. The server links that Firebase account to the correct employee.
6. Employee dashboard shows only their own entries.

## Photo uploads
This starter accepts a photo URL field. For production, enable Firebase Storage and add authenticated upload rules before using direct photo uploads.

## Security notes
- All business data reads are controlled by Firestore Security Rules.
- Privileged creation/linking actions run in callable Cloud Functions.
- Employee access is scoped to `employeeUid` and `factoryId`.
- Owner invitation codes and employee access codes are one-time, hashed on the server, and expire.
- Use strong passwords and enable Firebase App Check before public launch.

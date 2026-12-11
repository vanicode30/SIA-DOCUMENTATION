# Movie SIA Firestore REST API

A Node.js and Express API for managing movie data in Firebase Cloud Firestore. This repository includes setup instructions, Postman request examples, Firebase Authentication, and the PDF submission guide.

**Documentation:** [API_DOCUMENTATION.pdf](./API_DOCUMENTATION.pdf) · **Runtime:** Node.js 22+ · **Default local port:** `3001`

## Quick start

1. Install [Node.js 22 or newer](https://nodejs.org/en/download).
2. Install dependencies from the lockfile:

   ```powershell
   npm ci
   ```

3. Put your Firebase Admin service-account JSON at `credentials/serviceAccountKey.json` (see [Firebase configuration](#firebase-configuration)).
4. Start the API:

   ```powershell
   npm start
   ```

5. In Postman, send `GET http://localhost:3001/api/health`. If the terminal reports a different port, use that port instead.

The API is intended for local Postman testing. It is not hosted by GitHub; see [Security notes](#security-notes) before exposing it publicly.

## Contents

- [Overview](#overview)
- [Quick start](#quick-start)
- [Project files](#project-files)
- [Firebase configuration](#firebase-configuration)
- [Start the server](#start-the-server)
- [Postman environment](#postman-environment)
- [Get a Firebase ID token](#get-a-firebase-id-token)
- [Authorization rules](#authorization-rules)
- [Routes](#routes)
- [Postman request examples](#postman-request-examples)
- [Movie data rules](#movie-data-rules)
- [Response codes and troubleshooting](#response-codes-and-troubleshooting)
- [Verification results](#verification-results)
- [Hosting](#hosting)
- [Security notes](#security-notes)
- [References](#references)

## Overview

The API supports movies, actors, directors, genres, and reviews. It also provides Oscar-marked movie queries, multi-genre filtering, and Firebase ID-token verification. Postman sends HTTP requests to the Express API; the server connects to Firestore using the Firebase Admin SDK.

All collection reads are public. `POST`, `PUT`, `PATCH`, and `DELETE` requests under `/api` require a valid Firebase Authentication **ID token** in the `Authorization` header. The route middleware verifies that token with Firebase Admin SDK.

## Project files

```text
configuration/           Firebase Admin and Firestore setup
controllers/              Request validation and Firestore operations
middleware/               Firebase ID-token verification
routes/                   API route definitions
utils/                    Firestore collection helpers
credentials/              Local service-account key (ignored by Git)
API_DOCUMENTATION.pdf     Printable API and Postman guide
package.json              Dependencies and npm scripts
package-lock.json         Locked dependency versions
server.js                 Express app and API entry point
README.md                 GitHub project documentation
```

Dependencies are declared in `package.json`: Express, CORS, and `firebase-admin`. Postman is used to send requests and does not need an npm package in this project.

## Firebase configuration

### Firestore service account (server connection)

The server expects a Firebase Admin SDK service account JSON file at:

```text
credentials/serviceAccountKey.json
```

In Firebase Console, open **Project settings → Service accounts**, generate a private key JSON, and place that file at the path above. The project's `configuration/firebaseConfig.js` checks the required service-account fields and initializes the Firestore client.

Do not rename the JSON file unless you also change `configuration/firebaseConfig.js`. The `credentials/` folder is ignored by Git. Keep the key on your computer for local use, but never commit it, upload it to GitHub, email it, or include it in the PDF. If it was ever pushed to a repository, revoke and replace that key in Firebase Console; deleting it in a later commit does not remove it from Git history.

### Firebase Authentication user (Postman sign-in)

In Firebase Console, enable **Authentication → Sign-in method → Email/Password**. Use an existing account under **Authentication → Users**, or create a dedicated test account with the Sign Up request in [Get a Firebase ID token](#get-a-firebase-id-token). This account belongs to Firebase Authentication; it does not need a matching Firestore document.

The Firebase **Web API key** is available in **Project settings → General → Your apps → Web app → SDK setup and configuration**. The key identifies the Firebase project for the sign-in request; it is not the Bearer token. Keep the API key as a Postman variable and do not paste it into the API's `Authorization` field.

## Start the server

In the project folder, run:

```powershell
npm start
```

The server normally starts at `http://localhost:3001`. If that port is already occupied, it tries the next available port and prints the selected URL in the terminal. Use that exact port in Postman. For example, if the terminal says port 3002, use `http://localhost:3002` for every local API request.

Check that the process is responding:

```http
GET http://localhost:3001/api/health
```

Replace `3001` with the port printed by the server. A healthy server returns `200 OK`:

```json
{
  "status": "ok",
  "sequentialMovieDocumentIds": true,
  "reuseDeletedMovieIds": true
}
```

## Postman environment

Create a Postman environment and add these variables. Keep the Web API key, password, and ID token private. Set `baseUrl` to the exact port shown in the server terminal.

| Variable | Example value |
| --- | --- |
| `baseUrl` | `http://localhost:3001` |
| `firebaseWebApiKey` | `<Firebase Web API key>` |
| `email` | `<Firebase Authentication email>` |
| `password` | `<Firebase Authentication password>` |
| `firebaseIdToken` | `<idToken from the sign-in response>` |
| `movieId` | `1` |
| `actorId` | `10` |
| `directorId` | `5` |
| `genreId` | `5` |
| `reviewId` | `<review document ID>` |

For local testing, set a collection's Authorization tab to **Bearer Token** and enter `{{firebaseIdToken}}` in the Token field. For `GET` collection reads, choose **No Auth**. The `GET /api/auth/me` route is an exception: it checks the Bearer token.

## Get a Firebase ID token

The Firebase Identity Toolkit request goes to Google, not to `localhost`. Set **Authorization → No Auth** and choose **Body → raw → JSON**. The Web API key stays in the URL; the request body contains the account credentials.

### Create a test account once

If you do not already have a Firebase Authentication account for testing, create one with a separate Postman request. Use a unique email address and a strong password. This creates an Authentication user, not a Firestore document.

```http
POST https://identitytoolkit.googleapis.com/v1/accounts:signUp?key={{firebaseWebApiKey}}
```

Send this raw JSON body:

```json
{
  "email": "{{email}}",
  "password": "{{password}}",
  "returnSecureToken": true
}
```

The successful response includes `idToken`. Copy that value into `firebaseIdToken` and use it as the Bearer token on protected API requests. If Firebase reports that the email already exists, use the sign-in request below instead. Do not repeat Sign Up to refresh a token.

### Sign in to an existing account

Use this request the first time if the account already exists, and again whenever you need a fresh ID token. Name the request **Firebase Sign In**.

```http
POST https://identitytoolkit.googleapis.com/v1/accounts:signInWithPassword?key={{firebaseWebApiKey}}
```

Set **Authorization → No Auth**. Under **Body → raw → JSON**, send:

```json
{
  "email": "{{email}}",
  "password": "{{password}}",
  "returnSecureToken": true
}
```

The response contains `idToken`, `refreshToken`, and `expiresIn`. Copy **`idToken`** into the `firebaseIdToken` environment variable. Do not use `refreshToken`, the Web API key, the service-account private key, or a Firebase custom token as the API Bearer token. The ID token expires; send this sign-in request again when it does.

On protected API requests, open **Authorization**, select **Bearer Token**, and enter:

```text
{{firebaseIdToken}}
```

Postman adds the `Authorization: Bearer <token>` header. Do not type the word `Bearer` into the Token field when the Bearer Token auth type is selected.

## Authorization rules

| Request | Authorization |
| --- | --- |
| `GET /api/health` | None |
| `GET /api/movies`, Oscar routes, and resource reads | None |
| `GET /api/auth/me` | Firebase ID token |
| `POST`, `PUT`, `PATCH`, `DELETE` under `/api` | Firebase ID token |
| Firebase sign-up or sign-in request to `identitytoolkit.googleapis.com` | No Auth; credentials go in JSON body |

The authorization middleware checks the token before the resource route. A missing, invalid, or expired ID token returns `401 Unauthorized`; the request does not write to Firestore.

## Routes

Use `{{baseUrl}}` for the local server origin. Path parameter `:id` is the document ID. Actor, director, and genre routes use numeric IDs such as `/api/directors/10`; movie routes also accept numeric `movieId` values.

| Method | Path | Auth | Purpose |
| --- | --- | --- | --- |
| `GET` | `/api/health` | No | Server health and movie-ID behavior |
| `GET` | `/api/auth/me` | Yes | Return UID and email from the verified token |
| `GET` | `/api/movies` | No | List movies; supports `ids` and genre filters |
| `GET` | `/api/movies/oscar` | No | List movies where `receivedOscar` is `true` |
| `GET` | `/api/movies/oscar-nominees` | No | Alias for the Oscar-marked movie list |
| `GET` | `/api/movies/no-oscar` | No | List movies where `receivedOscar` is `false` |
| `GET` | `/api/movies/:id` | No | Get one movie by document ID or numeric movie ID |
| `POST` | `/api/movies` | Yes | Create movie; server assigns numeric ID |
| `PUT` | `/api/movies/:id` | Yes | Replace movie fields |
| `PATCH` | `/api/movies/:id` | Yes | Update selected movie fields |
| `DELETE` | `/api/movies/:id` | Yes | Delete movie |
| `GET` | `/api/{collection}` | No | List actors, directors, genres, or reviews; optional `ids` query |
| `GET` | `/api/{collection}/:id` | No | Get one actor, director, genre, or review |
| `POST` | `/api/{collection}` | Yes | Create an actor, director, genre, or review |
| `PUT` | `/api/{collection}/:id` | Yes | Replace an actor, director, genre, or review |
| `PATCH` | `/api/{collection}/:id` | Yes | Update selected fields |
| `DELETE` | `/api/{collection}/:id` | Yes | Delete a document |

In these resource paths, `{collection}` is exactly one of `actors`, `directors`, `genres`, or `reviews`.

### Collection query parameters

All list routes support `ids` to retrieve specified Firestore document IDs. Actor, director, and genre IDs are numeric; pass them as digits in the URL. Use a comma-separated list or repeat the parameter:

```http
GET {{baseUrl}}/api/actors?ids=10,4
GET {{baseUrl}}/api/genres?ids=5&ids=2
GET {{baseUrl}}/api/movies?ids=1,2
```

Missing IDs are omitted from the response. `ids` matches Firestore document IDs; it is not a general text search. For movies, numeric document IDs currently match their numeric `movieId` values.

### Movie genre search

`GET /api/movies` accepts one to four numeric genre IDs in `genreIds`. By default, `match=all`: every requested genre must be on a movie. Set `match=any` to return movies that have at least one requested genre. The singular parameter `genreId` is also accepted for one genre. The filter can be combined with `ids`.

```http
GET {{baseUrl}}/api/movies?genreIds=5,2
GET {{baseUrl}}/api/movies?genreIds=5,2&match=any
GET {{baseUrl}}/api/movies?ids=1,2&genreIds=5,2
```

The `genreIds` parameter filters the stored movie `genreIds` array. It does not search genre names. Use `GET /api/genres?ids=5,2` to retrieve those genre documents.

### Oscar route meaning

`/api/movies/oscar` and `/api/movies/oscar-nominees` return movies whose `receivedOscar` field is exactly `true`. `/api/movies/no-oscar` returns movies where it is exactly `false`. These routes are public GET requests and need no Bearer token. The field does not distinguish Oscar nominations from wins, so the Oscar routes return records marked true rather than a separate nominee-only data model.

```http
GET {{baseUrl}}/api/movies/oscar
GET {{baseUrl}}/api/movies/no-oscar
```

## Postman request examples

### 1. List movies

```http
GET {{baseUrl}}/api/movies
```

Choose **No Auth**. Response: `200 OK` with a JSON array sorted by numeric `movieId`.

### 2. Get movies with two genres

```http
GET {{baseUrl}}/api/movies?genreIds=5,2
```

Choose **No Auth**. With no `match` parameter, both genre IDs `5` and `2` must be on each returned movie. To match either one:

```http
GET {{baseUrl}}/api/movies?genreIds=5,2&match=any
```

### 3. Create a movie

Select `POST`, set the URL to `{{baseUrl}}/api/movies`, choose **Authorization → Bearer Token**, and set the Token to `{{firebaseIdToken}}`. Under **Body → raw → JSON**, send:

```json
{
  "title": "Titanic API Demo",
  "description": "A Postman demonstration record about two passengers who meet aboard the RMS Titanic.",
  "releaseYear": 1997,
  "genreId": 5,
  "genreIds": [5, 2],
  "directorId": 5,
  "duration": 195,
  "rating": 7.9,
  "receivedOscar": true,
  "posterURL": "",
  "trailerURL": "",
  "leadActorId": 4
}
```

The example uses numeric references from the current Firestore data: genre `5` (Disaster), genre `2` (Romance), director `5` (James Cameron), and actor `4` (Leonardo DiCaprio). Confirm they still exist before using the example. Change the title if a demo record already exists. This request creates a real document.

Expected success: `201 Created`. The response includes `id` and `movieDocId` as numeric-looking Firestore document path strings, and `movieId` as a JSON number. The server assigns `userId` from the verified token.

### 4. Get one movie

```http
GET {{baseUrl}}/api/movies/{{movieId}}
```

Choose **No Auth**. First run `GET /api/movies` and copy the desired `id` or `movieId` into the `movieId` environment variable. Movie IDs are numbers in JSON, but use the value as a path segment in the URL.

### 5. Replace a movie with PUT

Select `PUT`, use `{{baseUrl}}/api/movies/{{movieId}}`, and choose **Bearer Token** with `{{firebaseIdToken}}`. PUT sends a replacement representation, so send the full movie body. For example:

```json
{
  "title": "Titanic API Demo",
  "description": "Updated full movie record sent with PUT.",
  "releaseYear": 1997,
  "genreId": 5,
  "genreIds": [5, 2],
  "directorId": 5,
  "duration": 195,
  "rating": 8.0,
  "receivedOscar": true,
  "posterURL": "",
  "trailerURL": "",
  "leadActorId": 4
}
```

The existing `movieId`, Firestore document ID, and original `userId` are preserved by the server. Omitting optional fields can replace them with empty strings or `null`; include the full representation to avoid that. Expected success: `200 OK`.

### 6. Update selected movie fields with PATCH

Select `PATCH`, use `{{baseUrl}}/api/movies/{{movieId}}`, and authorize with the Bearer token. Send only the fields to change:

```json
{
  "rating": 8.1,
  "description": "Updated rating and description."
}
```

PATCH merges these fields with the existing movie and validates the resulting record. Expected success: `200 OK`.

### 7. Delete a movie

Select `DELETE`, use `{{baseUrl}}/api/movies/{{movieId}}`, and authorize with the Bearer token. No request body is needed. This permanently deletes the selected movie document. Expected success: `200 OK` with the deleted `id` and `movieId`. A deleted numeric movie ID is available for reuse by the next movie POST.

### 8. Create an actor

Select `POST {{baseUrl}}/api/actors`, authorize with the Bearer token, and send raw JSON:

```json
{
  "firstName": "Sample",
  "lastName": "Performer",
  "nationality": "American",
  "birthyear": 2000
}
```

The API assigns the next available positive numeric ID. If an actor ID was just deleted through this API, the next actor POST reuses that exact number first. You may provide `actorId` as a positive JSON integer if you need a specific unused number; a string such as `"actor10"` is rejected. An ID already in use returns `409 Conflict`. Expected success: `201 Created` with numeric `id` and `actorId` fields.

### 9. Create a director

Select `POST {{baseUrl}}/api/directors`, authorize with the Bearer token, and send:

```json
{
  "firstName": "Sample",
  "lastName": "Director",
  "nationality": "American",
  "birthyear": 1985
}
```

The API assigns the next available positive numeric ID. If a director ID was just deleted through this API, the next director POST reuses that exact number first. If supplied, `directorId` must be a positive JSON integer. Expected success: `201 Created` with numeric `id` and `directorId` fields.

### 10. Create a genre

Select `POST {{baseUrl}}/api/genres`, authorize with the Bearer token, and send:

```json
{
  "genreName": "Adventure",
  "description": "Stories centered on exploration and exciting events."
}
```

The API assigns the next available positive numeric ID. If a genre ID was just deleted through this API, the next genre POST reuses that exact number first. For example, deleting genre `10` and then creating a genre assigns `10` again, even if a lower-numbered gap exists. If supplied, `genreId` must be a positive JSON integer. Use `genreName` (the API also accepts the legacy spelling `genrename`). Expected success: `201 Created` with numeric `id` and `genreId` fields.

To confirm this in Postman, send an authenticated `DELETE {{baseUrl}}/api/genres/10`, then send an authenticated `POST {{baseUrl}}/api/genres` with a genre body. The POST should return `201 Created` and `"genreId": 10`. Use a temporary record when trying this against your live Firestore data. The same sequence applies to `/api/actors/:id` and `/api/directors/:id`.

### 11. Create a review

Select `POST {{baseUrl}}/api/reviews`, authorize with the Bearer token, and send:

```json
{
  "reviewId": "review_demo_unique",
  "movieId": 1,
  "movieDocId": "1",
  "reviewerName": "Postman Demo",
  "rating": 5,
  "comment": "A memorable movie with a strong story."
}
```

`movieId` must be a number and must match the movie at `movieDocId`. You can get both values from `GET /api/movies`. The API sets `reviewDate` on the server. The `reviewId` may be omitted for an automatically generated document ID. Expected success: `201 Created`.

### 12. Other collection requests

The same route pattern works for actors, directors, genres, and reviews:

```http
GET    {{baseUrl}}/api/{collection}
GET    {{baseUrl}}/api/{collection}?ids={id1},{id2}
GET    {{baseUrl}}/api/{collection}/{id}
POST   {{baseUrl}}/api/{collection}
PUT    {{baseUrl}}/api/{collection}/{id}
PATCH  {{baseUrl}}/api/{collection}/{id}
DELETE {{baseUrl}}/api/{collection}/{id}
```

Replace `{collection}` with `actors`, `directors`, `genres`, or `reviews`. IDs for actors, directors, and genres are numeric path segments (for example, `/api/directors/10`); review IDs remain Firestore document IDs. All four write methods need the Bearer token. For PUT, send every required field for that type. For PATCH, send a non-empty JSON object containing only fields to change. DELETE requires no JSON body.

For PUT, use the corresponding complete actor, director, genre, or review body from the create examples above, change the method to `PUT`, and put that resource's ID in the URL. Do not include a new ID in the body to rename the existing document. These PATCH bodies are examples of a one-field or two-field partial update; select **PATCH**, use the shown URL, and authorize with `{{firebaseIdToken}}`:

```http
PATCH {{baseUrl}}/api/actors/{{actorId}}
```

```json
{
  "nationality": "Canadian"
}
```

```http
PATCH {{baseUrl}}/api/directors/{{directorId}}
```

```json
{
  "birthyear": 1975
}
```

```http
PATCH {{baseUrl}}/api/genres/{{genreId}}
```

```json
{
  "description": "Updated genre description."
}
```

```http
PATCH {{baseUrl}}/api/reviews/{{reviewId}}
```

```json
{
  "rating": 4,
  "comment": "Updated after another viewing."
}
```

Each successful PUT or PATCH returns `200 OK` with the updated document. Review updates set `reviewDate` again on the server.

## Movie data rules

| Field | Rule |
| --- | --- |
| `title` | Required non-empty string, maximum 140 characters |
| `description` | Required string, maximum 1,200 characters |
| `releaseYear` | Required integer from 1888 through 2100, or `null` |
| `genreId` | Positive JSON integer; the first ID in `genreIds`, or empty when there are no genres |
| `genreIds` | Array of up to four existing numeric genre IDs; first entry must equal `genreId` |
| `directorId` | Existing numeric director ID or empty string |
| `duration` | Positive integer up to 1,000, or `null` |
| `rating` | Number from 0 through 10, or `null` |
| `receivedOscar` | Required JSON boolean (`true` or `false`) |
| `posterURL`, `trailerURL` | Strings; empty string is allowed |
| `leadActorId` | Existing numeric actor ID or empty/omitted |
| `movieId`, `movieDocId`, `userId` | Assigned/maintained by the API; do not send for create or try to change them |

Movie IDs start at 1. When a movie is created, the API finds the lowest available positive numeric ID and creates a Firestore document with that numeric string ID. It returns `movieId` as a number, and stores `movieDocId` as the same string as the document ID. Deleting a movie frees its number, so the next create can reuse that gap. Movie lists are sorted in ascending numeric ID order.

Actor, director, and genre IDs are stored as numeric fields and as digit-only Firestore document paths such as `actors/10`, `directors/10`, or `genres/10` (Firestore path segments themselves are text). The next POST in each collection first reuses the most recently deleted ID for that collection. For example, after `DELETE /api/genres/10`, the next genre POST gets ID `10`, even if a lower-numbered gap exists. Otherwise, the allocator advances from the next available number. The `_apiMetadata` collection stores each entity collection's allocator state in `actorCounter`, `directorCounter`, or `genreCounter` documents (`value` and `reusableIds`). These counters and the document changes are updated in Firestore transactions. Delete through the API so the reusable-ID list is updated; deleting directly in the Firebase Console does not record which ID should be reused. The existing `_apiMetadata/movieCounter` is separate and remains unused by the movie allocator.

Actor and director creation require `firstName`, `lastName`, `nationality`, and integer `birthyear` from 0 through 2100. Genre creation requires `genreName` and `description`. Actor, director, and genre IDs are numeric JSON values; a recently API-deleted ID is reused by the next create in that collection. Review creation requires a positive numeric `movieId`, matching existing `movieDocId`, non-empty `reviewerName` up to 60 characters, integer `rating` from 1 through 5, and `comment` between 3 and 1,200 characters.

## Response codes and troubleshooting

| Status | Meaning in this API | What to check |
| --- | --- | --- |
| `200 OK` | GET, PUT, PATCH, DELETE, health, or token check succeeded | Inspect the JSON response |
| `201 Created` | A movie, actor, director, genre, or review was created | Save the returned document ID / movie ID |
| `400 Bad Request` | Invalid JSON shape, missing field, invalid value, or bad query | Compare body types and references with the rules above |
| `401 Unauthorized` | Missing, invalid, or expired Firebase ID token | Sign in again and set Authorization to Bearer Token |
| `404 Not Found` | Requested document ID does not exist | GET the collection and copy the exact ID |
| `409 Conflict` | Requested actor/director/genre/review ID already exists | Use a unique ID or omit it |
| `500 Internal Server Error` | Server or Firestore operation failed | Check the server terminal and Firebase configuration |

### Common Postman errors

- **Connection refused / site cannot be reached:** Run `npm start`, then use the port printed in the terminal. The server may choose 3002, 3003, or another available port when 3001 is occupied.
- **`Invalid protocol: get http:` or `post http:`:** Select GET/POST in the method dropdown, and enter only the URL in the URL field. Do not type the method name into the URL.
- **`401` and Firebase ID token required:** Choose Bearer Token and paste a current `idToken`, or repeat the Firebase sign-in request. Use No Auth for ordinary GET routes.
- **Firebase `INVALID_LOGIN_CREDENTIALS`:** Verify Email/Password sign-in is enabled and the email/password are correct. Sign In only works for an existing Authentication user. Create a new test user once with `accounts:signUp`; if the email already exists, use `accounts:signInWithPassword`.
- **`404` with “Cannot POST/PUT/PATCH/DELETE ...”:** Check that the method, path, and server port are correct. A delete uses `DELETE /api/movies/{id}`; a path typo or wrong port may reach a different app.
- **`400` on movie create/update:** Ensure JSON uses numbers/booleans without quotes, the first `genreIds` item matches `genreId`, and all referenced genre/director/actor documents exist.
- **Movie or review not found:** Copy the `id`, `movieId`, and `movieDocId` values from a fresh GET response. Reviews use a numeric `movieId` and a string `movieDocId` that must refer to the same movie.

## Verification results

The project JavaScript files passed `node --check`. On December 11, 2026, the API was started locally and its live Firestore-backed routes were checked:

| Check | Result |
| --- | --- |
| `GET /api/health` | `200 OK` |
| `GET /api/movies` | `200 OK`; 9 records with numeric IDs 1–9 at audit time |
| `GET /api/movies/oscar` and `/oscar-nominees` | `200 OK`; 6 records at audit time |
| `GET /api/movies/no-oscar` | Added to return records where `receivedOscar` is `false`; use the request above |
| `GET /api/actors`, `/directors`, `/genres`, `/reviews` | `200 OK`; respectively 10, 9, 9, and 4 records at audit time |
| Actor, director, and genre IDs | Existing Firestore records migrated to numeric document paths and numeric `id`/entity-ID fields |
| Movie and `movieActors` references | Existing director, lead actor, and genre references converted to numbers; referenced records still resolve |
| `GET /api/directors/10`, `GET /api/genres/10` | `200 OK`; numeric IDs in JSON |
| `GET /api/movies?genreIds=5,2` | `200 OK`; matches returned using numeric genre IDs |
| Movie two-genre filter (`all` and `any`) | `200 OK`; returned matches from the live dataset |
| Actor, director, genre ID reuse | API delete stores the deleted ID in its collection counter; the next POST reuses the newest stored ID first |
| Invalid genre filter and invalid `match` | `400 Bad Request` |
| POST, PUT, PATCH, DELETE without token across all five resource routes | `401 Unauthorized`; no write was made |
| Authenticated POST, GET, PUT, PATCH, DELETE across all five resources | Create returned `201`; reads and updates/deletes returned `200`; deleted records returned `404` |
| Movie ID reuse | A temporary movie was assigned ID 10; after deletion the next temporary movie reused ID 10 |

Authenticated CRUD was exercised with a temporary Firebase user and test records. The temporary user and test records were removed after the checks. Do not copy a user ID token into documentation or submit one with the project.

## Hosting

GitHub stores the source code and documentation; it does not run this Express API. GitHub Pages serves static websites and cannot keep this Node.js server running. To use the API without starting it on your computer, deploy it to a host that supports Node.js web services.

This project is currently configured for local use: `configuration/firebaseConfig.js` reads `credentials/serviceAccountKey.json`. Keep that file out of GitHub. Before deployment, configure the server to read the service-account key from the hosting provider's secret-file or secret-variable feature. After deployment, use the provider's HTTPS URL as Postman's `baseUrl`; continue to send Firebase ID tokens for protected write requests.

The API has not been deployed by this repository. Review [Security notes](#security-notes) and restrict write access before making it publicly reachable.

## Security notes

- Keep `credentials/serviceAccountKey.json`, Firebase user passwords, and ID tokens private. Never commit them or add them to screenshots or the PDF.
- `credentials/`, `.env`, and `node_modules/` are listed in `.gitignore`.
- The server uses the Firebase Admin SDK, whose credentials are privileged. The API's Express middleware is what enforces the token requirement for its write routes.
- Any Firebase Authentication account in this project with a valid ID token currently has write access to all API records. If account sign-up is enabled, a new account may therefore be able to modify or delete every record. Limit who can create accounts or add role/ownership checks before public deployment.
- Collection GET routes are public. If that is not intended for a deployment, require authentication and restrict which data each account can read.
- Use HTTPS and review CORS and authorization policy before exposing the API publicly.

## References

- [Firebase Authentication REST API: Sign in with email and password](https://firebase.google.com/docs/reference/rest/auth/#section-sign-in-email-password)
- [Firebase Authentication REST API: Sign up with email and password](https://firebase.google.com/docs/reference/rest/auth/#section-create-email-password)
- [Verify Firebase ID tokens](https://firebase.google.com/docs/auth/admin/verify-id-tokens)
- [Add the Firebase Admin SDK to your server](https://firebase.google.com/docs/admin/setup)
- [Node.js downloads](https://nodejs.org/en/download)

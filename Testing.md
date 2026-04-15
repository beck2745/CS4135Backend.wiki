# Testing Strategy

## Frontend Testing
- Unit tests for components (Jest, React Testing Library)
- Integration tests for API calls
### authAPI.test.js 
it is a contract test for the file `adminAPI.js` and it passed because:
* Fetch is mocked using `vi.stubGlobal('fetch', ...)` and it is programmed to return the response that is specified by the test.
* Each test verifies that:
1. registerUser / loginUser called fetch with correct URL’s
2. When `ok:true`, the returned data matches the mock response
3. When `ok:false`, the function throws an error like “login failed”
The purpose of the test is to ensure that the authAPI code reads responses correctly and throws errors when expected.
### LoginPage.test.jsx (4 tests)
These are component tests for `LoginPage.jsx` and they pass because:
* `loginUser` from `authAPI `is mocked via `vi.mock(...)` so it has no real HTTP calls.
* useAuth context is also mocked, so the component doesn't need a real auth provider.
* The tests then use `@testing-library/react` to:
1.	Render the component and check for email/password fields and a submit button
2.	Simulate user input and clicks via fireEvent
3.	Assert that loginUser was called with the correct args, error messages appear on failure, and onShowRegister fires when clicked

## Backend Testing
- Unit tests for services
- Integration tests for repositories
- API endpoint tests
### * Auth Service - 
  The Auth service tests cover the core identity flows of the application. You begin by registering new users with different roles (STUDENT, TUTOR, ADMIN), verifying that the response includes a valid JWT token, email, role, and user ID. The login test confirms that correct credentials return a token while wrong credentials should return an error. The get and update profile tests check that a user's name can be retrieved and changed by ID, and that the refreshed token returned reflects the updated details.
### * Tutor Service - 
The Tutor service tests validate how tutors are discovered and how their profiles are managed. The search tests cover several scenarios: fetching all tutors with no filters, filtering by a specific skill (e.g. Photography), combining filters like verifiedOnly and minRating, and searching by a keyword. The skills list endpoint is tested to confirm it returns the distinct skill names in the system. Profile creation and update tests verify that a tutor can set their bio, hourly rate, and a list of skills with proficiency levels, and that those changes are reflected when fetching the profile by ID.
### * Booking Service - 
The Booking service tests cover the full lifecycle of a tutoring session. A booking is first created with a student ID, tutor ID, date, time, and subject. You then test fetching bookings from both the student's and tutor's perspective, as well as retrieving a single booking by its ID. The schedule endpoint is tested to confirm it returns a tutor's bookings for a specific date. Finally, the status-transition endpoints are each tested individually. Approve, reject, cancel, and complete to ensure a booking moves through its workflow correctly.
### * Reports Service - 
The Reports service tests verify that any logged-in user can flag inappropriate content. Two submission tests are included: one reporting a message by its ID and one reporting a user. Each test checks that the response includes the report ID, the content type, and the reason given. On the admin side, tests fetch all reports, filter by status (PENDING, DISMISSED, BLOCKED) and filter by content type (MESSAGE, USER). A single report can also be fetched by ID to inspect its full details.
### * Admin Service - 
The Admin service tests cover the moderation actions available only to administrators. The block test sends a POST to close a report and simultaneously block the offending content, passing the admin's ID and optional notes. The dismiss test does the same but marks the report as not a problem. The blocked content endpoints are tested both unfiltered and filtered by type, and the unblock (DELETE) test verifies that previously blocked content can be restored. The audit log tests confirm that every admin action is recorded, both globally and scoped to a specific report, giving a traceable history of all moderation decisions.
### * Reviews Service - 
The Reviews service tests validate the post-session feedback system. A review is created by linking it to a completed booking, a student ID, a tutor ID, a star rating, and a comment. The tests then confirm that all reviews for a given tutor can be retrieved, that a review tied to a specific booking can be fetched individually, and that the average rating endpoint correctly aggregates all ratings for a tutor into a single score.
### * Messages Service - 
The Messages service tests cover the in-session communication thread between a student and tutor. A thread is first created by providing a booking ID, establishing the conversation container. Tests then verify that the thread can be retrieved both by its own ID and by the booking it belongs to. A message is sent into the thread with a sender ID and content, and the final test fetches all messages in the thread to confirm the message appears in the conversation history.
### * Student Profile Service - 
The Student Profile service tests check that student biography information can be created and maintained. The create test registers a new student profile linked to an existing user ID, optionally including a biography. The get test retrieves that profile by user ID and confirms the biography is returned correctly. The update test sends a revised biography and verifies the saved version reflects the change, trimming any extra whitespace as the service is designed to do.


## Test Coverage Goals
- Minimum 70% code coverage
- All critical paths tested

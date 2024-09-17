# Goal
Improve the polls application by adding features such as logging in, single voting system and logging of events.

# Milestone
- Users can registers, log in, and log out.
- Each user will al most give one vote to a poll.
- The vote of each user is documented and can be changed by the user.

# Features
- Implement user authentication for voting.
- Limit each user to one vote per poll.
- Allow users to modify their previous votes.
- Show the user's previous vote when they revisit a poll.
- Provide visual feedback after a vote is successfully submitted.
- Set up login and logout functionality with UI indicators.
- Implement logging for significant events.
- Use Django Messages to display user feedback.

# Acceptance Criteria
- A visitor must authenticate (login) in order to submit a vote or change his vote(s).
- An authenticated user gets only 1 vote per poll.
- A user can change his vote on a poll during the voting period and his new vote replaces his old vote.
- If a user selects a poll he already voted on, the list of choices shows which choice he/she previously selected.
- When a user submits a vote there is visual confirmation of his vote, such as a message on the results page “Your vote for xxxx has been recorded”.
- A visitor can login and logout.
- A link for “Login” or “Logout” is shown on all web pages.
- Anyone can view the list of polls and poll results 
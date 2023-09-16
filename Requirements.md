## Requirements

1. Authorized administrators can create, edit, and manage poll questions and choices through an admin interface.
2. Users can view and participate by voting on the available poll questions.
3. Everyone, authenticated or not can see the total number of votes for each choice in the poll.
4. The poll questions and their respective choices, along with user responses, are stored in a database.
5. Each poll has a specified publication date, and it should become visible to users on or after this designated date.
6. Users can only vote on polls that are available within the specified end date.
7. The web application redirects to the polls index page if someone goes to the base URL of the website or the unavailable polls.
8. Sensitive configuration data are externalized.
9. Users can see the poll results without voting.
10. A User can login and logout.
11. Users must login to vote. If not logged in, users are redirected to the login page.
12. Users can view their previous votes for each poll question.
13. Users can change their previous votes for each poll question.
14. The navigation bar is consistently displayed across web pages and contains a login or logout link.
15. A visual confirmation message is displayed when a user successfully submits a vote.
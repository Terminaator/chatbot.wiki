1. We let some potential end users test our application. Here is their summary
* There are still quite a lot of uncovered questions. Had some difficulty asking about things help command offers, but mostly got his answer. Said that it's fairly easy to use.
* Also had a lot of unanswered questions at first. Tried to ask questions that we couldnt cover yet. Sometimes used synonyms, that should have been correct, but sentenceProcesser didnt know them. Said that Help command should be more visible. Overally was easy to use.
* Also had unanswered questions at the beginning. After about 10 minutes knew what to ask for. Gave some recommendations: Improve help command, make to bot say what's missing from the users querry more often. for example user asks "hindamine", then the bot should say that the user should specify course.

2. This held true.

3.

4. 

5. On desktop and tablet it's currently fine. On mobile the app is a too long. Our app was back-end focused. The front end was only made so we could show our app better.

6. To test this I used a google chrome extension called RESTful Stress. I decided to test the bot with 20 with 10ms delays because if it can answer all these in 3s, it should easily do 10. For the question I chose "Mitu eap on tarkvaraprojekt?". The settings I used: ![Settings](https://i.imgur.com/65inLo5.png)

This is the result: ![Stress test](https://i.imgur.com/oYPQV9S.png)

As you can see the bot answered to 20 questions in 2s

7. Upon error, the bot says "Ma tõesti ei tea" and the user can ask again.

8. We made the project as easy to understand as possible. We also created guides for installing the application and adding new questions.

9.

10. All the project's initial architectural choices remained the same.
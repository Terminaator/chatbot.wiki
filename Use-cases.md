## UC-1 First time opening the chat

### Preconditions
User is not in chat with the bot and never has been

### Primary actor
User

### Main scenario  [prototype](https://www.figma.com/proto/Dvlilx9FdrLKDFCviAOpTNvK/chatbot?node-id=11%3A2&scaling=min-zoom)
1. User opens the chat
2. The chat is empty
3. The bot greets the user
4. The bot asks how it can help the user
5. The bot also sends a help command

### Alternative scenario(s) [prototype](https://www.figma.com/proto/Dvlilx9FdrLKDFCviAOpTNvK/chatbot?node-id=24%3A57&scaling=min-zoom)
* The bot greets the user by name if the user is authenticated

### Functional requirements covered: 
4. The bot should greet the user in the beginning of the conversation.
5. User should be able to ask instructions how to use this chatbot with a specified keyword from the bot.

### Related issues:
[#10](https://github.com/Terminaator/chatbot/issues/10)
[#11](https://github.com/Terminaator/chatbot/issues/11)
[#12](https://github.com/Terminaator/chatbot/issues/12)
[#20](https://github.com/Terminaator/chatbot/issues/20)
[#21](https://github.com/Terminaator/chatbot/issues/21)
[#24](https://github.com/Terminaator/chatbot/issues/24)

## UC-2 Asking a simple question

### Preconditions
User is not in the chat

### Primary actor
User

### Main scenario  [prototype](https://www.figma.com/proto/Dvlilx9FdrLKDFCviAOpTNvK/chatbot?node-id=24%3A326&scaling=min-zoom)
1. User opens the chat
2. User asks the bot a simple question "Mitu eap on kursusel tarkvaraprojekt?"
3. The bot answers "Tarkvaraprojekti maht on 6 eap."

### Alternative scenario - authenticated  [prototype](https://www.figma.com/proto/Dvlilx9FdrLKDFCviAOpTNvK/chatbot?node-id=27%3A0&scaling=min-zoom)
1. User opens the chat
2. User asks the bot a simple question about personal data "Mis mu matrikli number on?"
3. The bot answers "m345235"


### Functional requirements covered:
3. User should be able communicate with the bot in natural Estonian language.
2. User should be able to ask the bot about general information like:
* courses in UT
1. User should be able to ask the bot about his/hers:...

### Related issues:
[#10](https://github.com/Terminaator/chatbot/issues/10)
[#11](https://github.com/Terminaator/chatbot/issues/11)
[#12](https://github.com/Terminaator/chatbot/issues/12)
[#16](https://github.com/Terminaator/chatbot/issues/16)
[#21](https://github.com/Terminaator/chatbot/issues/21)
[#25](https://github.com/Terminaator/chatbot/issues/25)
[#26](https://github.com/Terminaator/chatbot/issues/26)
[#27](https://github.com/Terminaator/chatbot/issues/27)
[#28](https://github.com/Terminaator/chatbot/issues/28)


## UC-3 Asking an unauthorized question

### Preconditions
User is not in the chat and isn't authenticated

### Primary actor
User

### Main scenario [Prototype](https://www.figma.com/proto/Dvlilx9FdrLKDFCviAOpTNvK/chatbot?node-id=2%3A83&scaling=min-zoom)
1. User opens the chat
2. User asks the bot a question that requires authentication
3. The bot says that it can't answer the question unless user logs in
4. User authenticates
5. User asks the question again
6. The bot answers

### Alternative scenario(s)
* Some information could still be out of reach. So the bot would still say that the user doesn't have access to it.

### Functional requirements covered:
1. User should be able to authenticate with their UT username and password.
1. User should be able to ask the bot about his/hers:
* general data (number of study book, Id code, etc)
* notifications (show number of new messages)
* course schedule
2. User should be able to ask the bot about Lecturers' office hours
3. User should be able to ask the bot about people in UT

### Related issues:
[#10](https://github.com/Terminaator/chatbot/issues/10)
[#11](https://github.com/Terminaator/chatbot/issues/11)
[#12](https://github.com/Terminaator/chatbot/issues/12)
[#16](https://github.com/Terminaator/chatbot/issues/16)
[#21](https://github.com/Terminaator/chatbot/issues/21)
[#22](https://github.com/Terminaator/chatbot/issues/22)
[#25](https://github.com/Terminaator/chatbot/issues/25)
[#26](https://github.com/Terminaator/chatbot/issues/26)
[#27](https://github.com/Terminaator/chatbot/issues/27)



## UC-4 Asking a question with a typo in keyword

### Preconditions
User is not in the chat

### Primary actor
User

### Main scenario [Prototype](https://www.figma.com/proto/Dvlilx9FdrLKDFCviAOpTNvK/chatbot?node-id=44%3A553&scaling=min-zoom)
1. User opens the chat
2. User asks a question with a typo like "Mitu eap on kursusel tarkvraprojekt?"
3. The bot asks specifying question "Kas mõtlesite kursust tarkvaraprojekt?"
4. User answers "jah"
5. The bot answers to initial question "Tarkvaraprojekti maht on 6 eap."

### Alternative scenario(s)
* The user can answer with different course name in which case the bot's answer would also chance.
* The user can give a disagreeing answer like "ei", in which case the bot should ask another specifying question.


### Functional requirements covered:
2. The bot should ask the User for specifying questions if required.

### Related issues:
[#10](https://github.com/Terminaator/chatbot/issues/10)
[#11](https://github.com/Terminaator/chatbot/issues/11)
[#12](https://github.com/Terminaator/chatbot/issues/12)
[#16](https://github.com/Terminaator/chatbot/issues/16)
[#21](https://github.com/Terminaator/chatbot/issues/21)
[#23](https://github.com/Terminaator/chatbot/issues/23)
[#25](https://github.com/Terminaator/chatbot/issues/25)
[#26](https://github.com/Terminaator/chatbot/issues/26)
[#27](https://github.com/Terminaator/chatbot/issues/27)


## UC-5 Asking a question with not enough information

### Preconditions
User is not in the chat

### Primary actor
User

### Main scenario [Prototype](https://www.figma.com/proto/Dvlilx9FdrLKDFCviAOpTNvK/chatbot?node-id=51%3A311&scaling=min-zoom)
1. User opens the chat
2. User asks a unspecific question like "tarkvaratehnika"
3. The bot asks specifying question "Mulle tundub, et sa tahtsid küsida infot kursuse kohta. Kursuse kohta saad küsida eelduaineid, eapde arvu ja ainekoodi. Palun täpsusta!"
4. User answers "eap"
5. The bot answers "Tarkvaraprojekti maht on 6 eap."

### Alternative scenario(s)
* The questions may vary

### Functional requirements covered:
2. The bot should ask the User for specifying questions if required.

_edit_: Changed the question but the idea is the same

### Related issues:
[#10](https://github.com/Terminaator/chatbot/issues/10)
[#11](https://github.com/Terminaator/chatbot/issues/11)
[#12](https://github.com/Terminaator/chatbot/issues/12)
[#16](https://github.com/Terminaator/chatbot/issues/16)
[#21](https://github.com/Terminaator/chatbot/issues/21)
[#25](https://github.com/Terminaator/chatbot/issues/25)
[#26](https://github.com/Terminaator/chatbot/issues/26)
[#27](https://github.com/Terminaator/chatbot/issues/27)
[#29](https://github.com/Terminaator/chatbot/issues/29)
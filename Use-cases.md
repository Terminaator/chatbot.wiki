## UC-1 First time opening the chat

### Preconditions
User is not in chat with the bot and never has been

### Primary actor
User

### Main scenario
1. User opens the chat
2. The chat is empty
3. The bot greets the user
4. The bot asks how it can help the user
5. The bot also sends a help command

### Alternative scenario(s)
* The bot greets the user by name if the user is authenticated

## UC-2 Asking a simple question

### Preconditions
User is not in the chat

### Primary actor
User

### Main scenario
1. User opens the chat
2. User asks the bot a simple question "Mitu eap on tarkvaraprojekt?"
3. The bot answers "Tarkvaraprojekti maht on 6 eap."

### Alternative scenario(s)
* The question and answer may vary

## UC-3 Asking an unauthorized question

### Preconditions
User is not in the chat
User is not authenticated

### Primary actor
User

### Main scenario
1. User opens the chat
2. User asks the bot a question that requires authentication
3. The bot says that it can't answer the question unless user logs in
4. User authenticates
5. User asks the question again
6. The bot answers

### Alternative scenario(s)
* Some information could still be out of reach. So the bot would still say that the user doesn't have access to it.
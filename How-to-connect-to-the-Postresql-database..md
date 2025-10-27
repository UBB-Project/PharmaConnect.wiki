## Docker 

First things first. Run the docker-compose.yml file. 

 * Windows: look up Docker Desktop ( i don't have windows to help you. Look up a tutorial or something). You can do it from the terminal if you are feeling adventures. Up to you. 

 * IOS: navigate to the project directory in the terminal ( with ```cd``` ) until you arrive at the ```Pharma Connect``` project. Do a ```ls``` and you should see ( at this moment) ``` backend frontend docker-compose.yml```. If you see the ```docker-compose.yml``` you can write ```docker compose up``` and everything should work. If not, consider Docker Desktop ( might run into some problems here, let me know if so. It requires some modification of a file. Not hard but i have to ask around how. )

 * Linux: save as IOS, but no Docker Desktop... That is cringe :)

## Connecting 

In Intellij. Head over to the right bar, where the database icon is located. 

<img width="106" height="325" alt="image" src="https://github.com/user-attachments/assets/5060cc7e-2f3e-4a28-af98-63209846dc18" />

From there you need to add a new database by selecting the ```+``` button then ```Data Source``` then ```PostreSQL```

<img width="500" height="288" alt="image" src="https://github.com/user-attachments/assets/406c3bbd-0190-4819-a128-7f5f1c66d260" />

For you ```PostresSQL``` might be a bit down in the list. Don't worry it's alphabetically sorted.

Then you will be faced with this window:
<img width="828" height="717" alt="image" src="https://github.com/user-attachments/assets/93f2e142-ecaf-4a54-bb46-f99a9b6735a7" />

Where you only need to modify the following:

```
User: user
Password: password
Database: pharmaconnect
```

If you see that you have to download something. Do it from this window. 

Test your connection. It should be something like this: 
<img width="426" height="185" alt="image" src="https://github.com/user-attachments/assets/ab1b3fee-f8a0-461b-8ae8-eba97858f89d" />


Should you encounter problems let me know so I can help
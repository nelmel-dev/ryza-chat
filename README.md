# ryza-chat
Creating a Twitch-integrated chat overlay which is stylized after the dialog boxes from Atelier Ryza

## Reference:
![Reference screenshot from the Atelier Ryza game](screenshots/reference.png)

## Progress:
Added options for emotes/cheer display, command tagging, and link tagging - and added styling for highlight-message redeems\
![Chat messages with emotes, command tagging, and link tagging enabled](screenshots/ryza-0.15-scrreenshot01.png)

New StreamElements config options for emotes, cheers, command tagging, and link tagging\
![Emote/Tag config options](screenshots/ryza-0.15-scrreenshot02.png)

Emote display (if diabled, the emote text will instead be tagged)\
![Emote display](screenshots/ryza-0.15-scrreenshot03.png)

Cheer display (if diabled, the cheer text will instead be tagged)\
![Cheer display](screenshots/ryza-0.15-scrreenshot04.png)

Message styling for the Highlight Message redeem\
![Highlighted message display](screenshots/ryza-0.15-scrreenshot05.webp)

Additional changes:
- **css:**  Changed font-size units from pt to px
- **css:**  Changed username font from Calibri to Arial
- **html/css:**  Changed message font from Calibri to Carlito *(Calibri is Windows-specific, so switched to equivalent Google web font)*
- **css:**  Set a min-height on the message panel to account for blank messages
- **css:**  Resized emotes
- **css:**  Added glow effect to cheer emotes
- **css:**  Adjusted positioning of footer text
- **js:**  Added ``<div class="message-content-box">`` wrapper around chat message content to give additional flexibility for css styling
- **js:**  Updated user color logic to populate user's chat color into a new ``--user-color`` custom property which can then be used as input for additional styling within the css

## JSFiddle:
[ryza-chat 0.15](https://jsfiddle.net/nelmel_dev/ho5r1bpy/)
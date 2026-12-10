# ryza-chat
Creating a Twitch-integrated chat overlay which is stylized after the dialog boxes from Atelier Ryza

## Reference:
![Reference screenshot from the Atelier Ryza game](screenshots/reference.png)

## Progress:
Updated display/styling for localized usernames and cleaned up codebase
- **css:**  Added top fade to the twitch-chat container
- **css/js:**  Added check for localized names and updated output to display both names
- **js:**  Corrected Lead Moderator badge check in getUserRoles()
- **js:**  Updated bot check in getUserRoles() to also check if the user has the Chat Bot badge
- **js:**  Refactored sample message logic into a dedicated SampleMessagePool static class

![Updated output for localized usernames](screenshots/ryza-0.13-scrreenshot01.png)

## JSFiddle:
[ryza-chat 0.13](https://jsfiddle.net/nelmel_dev/7pruvnta/)
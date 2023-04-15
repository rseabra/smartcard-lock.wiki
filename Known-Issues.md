# Nothing happens when token is removed!

It is possible that your setup is not recognizing the token as being inserted. Here's ways to help figure out what's happening...

Use d-spy or d-feet, connect to the **Session** bus and look for ``org.gnome.SettingsDaemon.Smartcard``. Expand ``/org/gnome/SettingsDaemon/Smartcard/Manager`` and execute method **GetInsertedTokens**:
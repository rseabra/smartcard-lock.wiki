# Nothing happens when token is removed!

It is possible that your setup is not recognizing the token as being inserted. Here's ways to help figure out what's happening...

Use d-spy or d-feet, connect to the **Session** bus and look for ``org.gnome.SettingsDaemon.Smartcard``. Expand ``/org/gnome/SettingsDaemon/Smartcard/Manager`` and execute method **GetInsertedTokens**, see if it get's you a list of inserted tokens:

**Good Status** With d-spy:
[[https://github.com/rseabra/smartcard-lock/blob/main/images/d-spy-getinsertedtokens.png]]

**Good Status** With d-feet:
[[https://github.com/rseabra/smartcard-lock/blob/main/images/d-feed-getinsertedtokens.png]]

**Bad Status** 
If you get something like the result below, an empty object list, then there's some problem because neither D-Bus not GNOME can detect any token:
[[https://github.com/rseabra/smartcard-lock/blob/main/images/empty-list-example.png]]

I have a computer where repeated executions with d-spy or d-feet **randomly** give me an empty list or a list with tokens. Something's wrong but not the extension.
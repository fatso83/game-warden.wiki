Welcome to the minecraft-monitor wiki!
I'll add some tips and tricks here.

# Making Minecraft work on Standard (non-Admin) user accounts

My kids are of course not allowed to be Admins on our family computer, so I set them up to have a restricted Standard account. This works fine for the most part, but Minecraft proved to be a bit of a struggle: it just would not open! The icon just bobs up and down for a while, while nothing happens. Trying to open the `launcher` ( /Applications/Minecraft.app/Contents/MacOS/launcher) shows no error in the terminal either.

It took some googling until I found it was a permissions issue. It turns out the launcher apps tries to download the newest version and that requires write rights for all users. So just execute the following to fix this:

```bash
sudo chmod  -R a+w /Applications/Minecraft.app
```

Do note that this also makes it possible for any user to _delete_ the app as well, but that is what you get when someone designs an app with this design flaw ...


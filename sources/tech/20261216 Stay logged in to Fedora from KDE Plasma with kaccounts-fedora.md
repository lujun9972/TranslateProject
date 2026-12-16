[#]: subject: "Stay logged in to Fedora from KDE Plasma with kaccounts-fedora"
[#]: via: "https://fedoramagazine.org/stay-logged-in-to-fedora-from-kde-plasma-with-kaccounts-fedora/"
[#]: author: "Onuralp SEZER https://fedoramagazine.org/author/thunderbirdtr/"
[#]: collector: "lujun9972/lctt-scripts-1705972010"
[#]: translator: " "
[#]: reviewer: " "
[#]: publisher: " "
[#]: url: " "

Stay logged in to Fedora from KDE Plasma with kaccounts-fedora
======

![][1]

If you maintain packages or work on Fedora infrastructure, your day probably starts the same way: open a terminal, type kinit, enter your password and a one-time code, and only then can fedpkg, koji and bodhi do their work. A week later the ticket can no longer be renewed and you do it all again, usually in the middle of a build.

GNOME users have had an answer to this for a long time, because GNOME Online Accounts can keep a Kerberos ticket alive. On KDE Plasma there was nothing similar. **kaccounts-fedora** fills that gap. It adds a Fedora account type to Online Accounts in System Settings, and once you log in it takes care of your Kerberos ticket for you.

The package is now in the official Fedora repositories and in EPEL 10, so using it is a single _dnf install_ away.

![][2]

### What it does

kaccounts-fedora has two parts. A plugin for Online Accounts handles logging in, and a small plugin in kded, the KDE background service, keeps the ticket valid afterwards.

  * **Log in once.** Add your account in System Settings. Your password is checked with FEDORAPROJECT.ORG right away and stored in KWallet.
  * **Renewal in the background.** Tickets are requested for 24 hours and are renewable for 7 days, the most Fedora allows. The ticket is renewed before it runs out, after your computer wakes from suspend and when the network comes back. Renewing needs no password and no code.
  * **A new ticket when needed.** When the week is over, a new ticket is requested with the stored password.
  * **Two-factor accounts work.** If your account uses two-factor authentication, you enter a one-time code when you add the account. After that you are not asked again for a week.
  * **Easy to clean up.** Removing the account deletes the ticket, the stored password and, if you saved one, the authenticator secret.



### Two-factor authentication

Most packagers have two-factor authentication turned on, so this part got the most attention.

When your ticket can no longer be renewed, a notification tells you a new code is needed. You can type the code straight into the notification with **Enter Code** , without opening a terminal or a separate window.

![][3]

If you prefer not to be asked at all, you can choose to keep your authenticator secret (the _otpauth://_ link you got when you set up two-factor authentication) in KWallet. Codes are then generated on your computer and the ticket is renewed without any prompt. This feature is off by default, and you should only use it on a computer you trust, because your password and your second factor then live in the same place.

![][4]

### Changing your password later

If you change your password on accounts.fedoraproject.org, or switch your two-factor setup, open **Fedora Account Settings** from the application launcher. It is also one click away from the **Settings** button on any Fedora notification.

Every change is checked by logging in to Fedora before it is saved, so a typo never ends up in your wallet, and your ticket is renewed at the same time.

![][5]

### Installing kaccounts-fedora

On Fedora 44 and newer:

```

    sudo dnf install kaccounts-fedora

```

On RHEL, CentOS Stream, AlmaLinux or Rocky Linux 10, [enable EPEL][6] first, then run the same command.

After installing, restart kded so it loads the new plugin:

```

    systemctl --user restart plasma-kded6.service

```

Then set up your account:

  1. Open **System Settings** and go to **Online Accounts**.
  2. Click **Add Account** and choose **Fedora**.
  3. Enter your Fedora Account System username and password.
  4. If your account uses two-factor authentication, tick the box and enter the current code from your authenticator app.



To check that it worked, run klist in a terminal. You should see a ticket for _[your-username@FEDORAPROJECT.ORG][7]_ , and from now on it stays valid without you doing anything.

If you want to try new versions before they reach the Fedora repositories, every release is also built in [COPR][8] as soon as it is tagged.

### Security

  * Your password, and the authenticator secret if you choose to store it, are kept only in KWallet.
  * A password or code that Fedora rejects is never retried automatically, so your account does not get locked.
  * Storing the authenticator secret is optional and off by default.



### Get involved

kaccounts-fedora is developed on [Fedora Forge][9]. Bug reports and ideas are welcome in the [issue tracker][10].

The user interface is translated on [Fedora Weblate][11]. Turkish, German, French and British English are complete, and every other common language is ready and waiting for a translator. If you speak one of them, a few minutes of your time would make a real difference.

If something does not work as expected, you can turn on debug output by adding the following to _~/.config/QtProject/qtlogging.ini_ :

```

    [Rules]
    org.kde.kaccounts.fedora=true

```

Then restart kded and watch the log:

```

    systemctl --user restart plasma-kded6.service
    journalctl --user -f | grep -i fedora

```

### Thanks

kaccounts-fedora builds on the original prototype by Nicolas Fella. Thanks to Neal Gompa for reviewing the package for Fedora, and to Steve Cossette for the French translation.

Happy packaging!

--------------------------------------------------------------------------------

via: https://fedoramagazine.org/stay-logged-in-to-fedora-from-kde-plasma-with-kaccounts-fedora/

作者：[Onuralp SEZER][a]
选题：[lujun9972][b]
译者：[译者ID](https://github.com/译者ID)
校对：[校对者ID](https://github.com/校对者ID)

本文由 [LCTT](https://github.com/LCTT/TranslateProject) 原创编译，[Linux中国](https://linux.cn/) 荣誉推出

[a]: https://fedoramagazine.org/author/thunderbirdtr/
[b]: https://github.com/lujun9972
[1]: https://fedoramagazine.org/wp-content/uploads/2026/12/featured-image-816x345.jpg
[2]: https://fedoramagazine.org/wp-content/uploads/2026/12/online-accounts-add-fedora-1024x769.png
[3]: https://fedoramagazine.org/wp-content/uploads/2026/12/notification-code-needed.png
[4]: https://fedoramagazine.org/wp-content/uploads/2026/12/login-dialog-two-factor.png
[5]: https://fedoramagazine.org/wp-content/uploads/2026/12/settings-window-984x1024.png
[6]: https://docs.fedoraproject.org/en-US/epel/getting-started/
[7]: mailto:your-username@FEDORAPROJECT.ORG
[8]: https://copr.fedorainfracloud.org/coprs/thunderbirdtr/kaccounts-fedora/
[9]: https://forge.fedoraproject.org/kde/kaccounts-fedora
[10]: https://forge.fedoraproject.org/kde/kaccounts-fedora/issues
[11]: https://translate.fedoraproject.org/projects/kaccounts-fedora/

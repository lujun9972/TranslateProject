[#]: subject: "Snow and Santa on Fedora Linux: Installing Xsnow and Gnomelets"
[#]: via: "https://fedoramagazine.org/snow-and-santa-on-fedora-linux-installing-xsnow-and-gnomelets/"
[#]: author: "Mino Mitrugno https://fedoramagazine.org/author/minomit/"
[#]: collector: "lujun9972/lctt-scripts-1705972010"
[#]: translator: " "
[#]: reviewer: " "
[#]: publisher: " "
[#]: url: " "

Snow and Santa on Fedora Linux: Installing Xsnow and Gnomelets
======

![][1]

As the holiday season arrives, your Fedora Linux desktop can join in the festivities too. If you are looking for a lightweight, fun, and completely open-source way to bring falling snow, Santa Claus, and winter cheer to your screen while you work or browse, there are two very simple solutions to install. **Xsnow** , a Unix/Linux classic modernized for today’s desktops. **Gnomelets** , an extension tailored for GNOME users on Fedora Workstation.

In this guide, we will walk through how to install and configure both tools. The guide also provides a description of what to expect on modern Wayland-based Fedora desktops.

### Xsnow

#### What Is Xsnow? A Holiday Classic for Over Thirty Years

Originally created over thirty years ago by Rick Jansen (remembered from the classic _xsnow-1.42_ ), **Xsnow** has been actively maintained and updated with a modern **GTK3** graphical interface. It no longer just drops a few white pixels down your screen. Today it lets you populate your desktop with over 300 randomly generated snowflake shapes, Santa’s sleigh (with or without Rudolph), a holiday train carrying gifts, winter scenery along the bottom of the screen, 3D flocks of birds, stars, meteors, a moon with a halo, and even a dynamic aurora borealis.

![][2]

#### Installing Xsnow on Fedora

One of the biggest advantages of Xsnow on Fedora is that it is packaged directly in the official repositories. There is no need to compile from source or enable third-party repositories.

Open a terminal and run:

```

    sudo dnf install xsnow

```

Once installed, you can launch it from your application menu or directly from the terminal:

```

    xsnow

```

#### Customizing Effects with the GTK3 Interface

When launched, Xsnow opens a control window organized into tabbed sections so you can tweak every detail in real time:

  * **Snow** : Controls the amount, size, and speed of the snowflakes.
  * **Santa** : Enables Santa’s sleigh (including variants with reindeer or the holiday train) and adjusts frequency and size.
  * **Scenery** : Adds snow-covered trees and winter landscapes along the bottom of your screen.
  * **Celestials** : Manages stars, meteors, moon phases, and the aurora borealis.
  * **Birds** : Enables and configures animated flocks of birds.
  * **Settings** : Lets you tune CPU usage via the _CPU-factor_ option, which is especially handy on laptops.



At the bottom of the control window, you will also find quick-action buttons:

  * **Defaults** (to restore default settings).
  * **Vintage** (to switch back to the classic look of the original 7 snowflakes).
  * **Hide menu** (to hide the control window while keeping the animations running).
  * **Quit xsnow**.



![][3]

![][4]

#### Important Note on Wayland and XWayland

On modern Fedora Workstation (GNOME) and Fedora KDE Plasma releases, the default graphical session uses **Wayland**. Xsnow still works by running through **XWayland** (GDK_BACKEND=x11), so you will be able to see falling snow, Santa, and the winter scenery on your screen without issues.

However, there is one noticeable difference compared to older X11 desktops. For security and window isolation reasons, Wayland does not expose the exact geometry of native windows to XWayland applications. As a result, **snow will not pile up on top of open window titlebars** —instead, it will continue falling smoothly across your screen and desktop background.

#### Handy CLI Flags and Saving Preferences

Hovering over the settings in the control window will display the command line options for the corresponding settings. Of course you can see the entire help text by using the -h option:

```

    xsnow -h

```

Any changes you make in the graphical interface are automatically saved to ~/.xsnowrc.

### Gnomelets

#### Adding Gnomelets on Fedora Workstation (GNOME)

If you are running **Fedora Workstation** with the GNOME desktop environment, you can complement —or pair— Xsnow with **Gnomelets**. This extension brings additional festive elements and holiday decorations to your desktop.

**Recommended Method:** Using Extension Manager

This method lets you search, install, and manage the extension graphically without having to set up browser integration add-ons.

  1. **Install Extension Manager** : Open a terminal and install it via Flatpak (or search for it directly in the **Software** app on Fedora)
flatpak install flathub com.mattjakeman.ExtensionManager
  2. **Search for the extension** : Launch **Extension Manager** , switch to the **Browse** tab, and type Gnomelets into the search bar.



I **nstall and enable** : Click **Install** next to the search result; the extension will be downloaded and enabled automatically.

![][5]

_(Once enabled, you can configure Gnomelets or turn it off with a single click from the_ **Installed** _tab in Extension Manager when the holiday season is over.)_

### **Conclusion**

With just a couple of commands, _dnf_ for Xsnow and _Extension Manager_ for Gnomelets - you can turn your Fedora desktop into a festive winter scene in minutes. When the holidays wrap up, simply quit Xsnow or toggle Gnomelets off to return to your everyday workspace.

--------------------------------------------------------------------------------

via: https://fedoramagazine.org/snow-and-santa-on-fedora-linux-installing-xsnow-and-gnomelets/

作者：[Mino Mitrugno][a]
选题：[lujun9972][b]
译者：[译者ID](https://github.com/译者ID)
校对：[校对者ID](https://github.com/校对者ID)

本文由 [LCTT](https://github.com/LCTT/TranslateProject) 原创编译，[Linux中国](https://linux.cn/) 荣誉推出

[a]: https://fedoramagazine.org/author/minomit/
[b]: https://github.com/lujun9972
[1]: https://fedoramagazine.org/wp-content/uploads/2026/12/xsnow-816x346.jpg
[2]: https://fedoramagazine.org/wp-content/uploads/2026/12/Schermata-del-2026-12-14-14-09-31-1024x563.png
[3]: https://fedoramagazine.org/wp-content/uploads/2026/12/Schermata-del-2026-12-14-14-06-38-1-1024x785.png
[4]: https://fedoramagazine.org/wp-content/uploads/2026/12/Schermata-del-2026-12-14-14-06-31-1024x785.png
[5]: https://fedoramagazine.org/wp-content/uploads/2026/12/Schermata-del-2026-12-14-14-42-00-814x1024.png

[#]: subject: "Hosting a Tor onion service with Nginx on Fedora Linux"
[#]: via: "https://fedoramagazine.org/hosting-a-tor-onion-service-with-nginx-on-fedora-linux/"
[#]: author: "Igor Giamoniano https://fedoramagazine.org/author/igorgbr/"
[#]: collector: "lujun9972/lctt-scripts-1705972010"
[#]: translator: " "
[#]: reviewer: " "
[#]: publisher: " "
[#]: url: " "

Hosting a Tor onion service with Nginx on Fedora Linux
======

![][1]

Photo by [Rubaitul Azad][2] on [Unsplash][3] [modified]

While experimenting, I decided to put a site on the Tor network. The address is a .onion with 56 characters before the suffix (you have probably seen something like ...kakjda.onion), served by an Nginx that listens only on loopback. The plumbing is intentionally short: two lines in torrc and one server block. What took time were three places where Fedora differs from distributions like Debian: the default server block inside nginx.conf, SELinux, and the firewalld zone on Workstation. This article is the step-by-step guide, pitfalls included.

_First, a note._ For many people the phrase "dark web" sounds scary, but the mechanism is openly documented by the Tor Project. The BBC, The New York Times, and the Freedom of the Press Foundation's SecureDrop use the same technology to offer access without tracking. What matters here is how it works.

### What you will build (and what you will not)

You will build an Nginx instance listening only on 127.0.0.1:8080, invisible to the local network and to the internet, and a Tor daemon that publishes that address as a v3 onion service. The site opens only in Tor Browser or in a client that speaks SOCKS5 to the local daemon.

What you will not build is absolute anonymity (this is where many people get it wrong). Tor hides the route between the visitor and the service, but it does not protect you from operational mistakes: a misconfigured service that leaks your IP address, a personal email address on the page, or metadata in a photo. Operational security is a separate topic. This article covers only the setup.

_A note on naming:_ For a long time Tor was called a Hidden Service. The Tor Project now uses Onion Service, but the torrc directive is still HiddenServiceDir for compatibility. It is the same thing.

### Prerequisites

If you are comfortable with dnf, systemctl, and editing configuration files, you can follow along. You will need:

  * Fedora 45 (Workstation, KDE Plasma Desktop, or Server)
  * sudo access
  * An internet connection
  * Any index.html



The semanage and audit2why commands, which appear later, come from the policycoreutils-python-utils package. It is already installed on Fedora 45. To verify this installation do the following:

```

    rpm -q policycoreutils-python-utils

```

No account, no sign-up, and no API key is needed. The .onion address is generated on your machine.

### Install Tor and Nginx

On Fedora, both of these come from the official repositories:

```

    sudo dnf install tor nginx

```

Fedora 45 ships Tor 0.4.9.18, the current stable release from the Tor Project. You do not need to add the Tor Project's RPM repository to run a v3 onion service: the v3 format has existed since Tor 0.3.2.9 and has been the default since 0.3.5. If you want new releases before they reach Fedora, the Tor Project maintains its own repository, but for this tutorial the Fedora package is enough.

Check the user the daemon will run as:

```

    id toranon

```

On Fedora, Tor runs as toranon. Keep that name in mind, because it comes back when we get to the service directory.

One Fedora detail worth remembering: services do not start at install time. Nothing is exposed until you run systemctl enable --now. On Debian, Nginx starts on port 80 during apt install, and that was the main trap in the Debian version of this guide. Here it is the opposite, and that helps: you finish the whole configuration before Nginx listens on anything.

### The firewalld zone on Workstation

On Fedora Workstation and Fedora KDE Plasma Desktop, the default firewall zone is FedoraWorkstation. Below port 1025 it allows only a few services (such as SSH), but it leaves every port from 1025 to 65535 open, for both TCP and UDP. Port 80 is closed. Port 8080 is not.

This has a direct consequence: if Nginx listened on 0.0.0.0:8080, any machine on the local network could reach it. That is why listen 127.0.0.1:8080 is not a matter of style. It is the actual protection. Check your zone before you start:

```

    sudo firewall-cmd --get-default-zone
    sudo firewall-cmd --list-all

```

On my Fedora 45 KDE machine, the output includes ports: 1025-65535/udp 1025-65535/tcp.

![][4]

On Fedora Server the default zone is more restrictive, but listening on loopback is still the right configuration.

And no, you do not need to open or close anything in the firewall for the onion service to work. Tor only makes outbound connections. Many people assume they need to open a port. They do not.

### Nginx on loopback only

Here is the first Fedora trap. Fedora's Nginx has no sites-enabled directory. The default server block, which listens on 80 and [::]:80, lives inside /etc/nginx/nginx.conf itself. If you only add a new file to /etc/nginx/conf.d/, the two blocks coexist, and ss shows Nginx listening on 0.0.0.0:80 and [::]:80 as well.

You need to comment out the entire default block in nginx.conf. Find it with:

```

    grep -n "listen.*80" /etc/nginx/nginx.conf

```

On Fedora 45 (Nginx 1.30.8), the block runs from line 32 to line 40, but check your own file before editing. This is the block:

```

    server {
            listen       80;
            listen       [::]:80;
            server_name  _;
            root         /usr/share/nginx/html;

            # Load configuration files for the default server block.
            include /etc/nginx/default.d/*.conf;
        }

```

Comment out this whole block, including the closing }. This was my best debugging story in this project: I commented out everything except the final }, and the http { } block closed early. The include /etc/nginx/conf.d/*.conf; line ended up outside the http block, and Nginx rejected the new file with:

```

    nginx: [emerg] "server" directive is not allowed here in /etc/nginx/conf.d/onion.conf:1
    nginx: configuration file /etc/nginx/nginx.conf test failed

```

![][5]

The message points to onion.conf, but the problem was the stray } in nginx.conf (been there).

Now create the onion service block in /etc/nginx/conf.d/onion.conf:

```

    server {
        listen 127.0.0.1:8080;
        server_name _;

        charset utf-8;
        server_tokens off;

        add_header X-Content-Type-Options "nosniff" always;
        add_header X-Frame-Options "DENY" always;
        add_header Referrer-Policy "no-referrer" always;

        root /var/www/onion;
        index index.html;

        location / {
            try_files $uri $uri/ =404;
        }
    }

```

In practice, the charset utf-8; line is required. Without it, Nginx does not tell the browser which encoding the page uses, and in my test Tor Browser showed "ServiÃ§o" instead of "Serviço". In the terminal, curl displayed it correctly, because curl only prints the bytes, and the terminal, which is already set to UTF-8, draws the characters. With that line, Nginx sends Content-Type: text/html; charset=utf-8 and the accent comes back.

![][6]

![][7]

The always parameter on add_header makes the headers appear on error responses too, such as a 404. Without it, Nginx sends them only on successful responses.

Port 8080 already has the SELinux label http_cache_port_t, which Nginx can use with no changes. If you choose another port, SELinux may block the bind. Check with:

```

    sudo semanage port -l | grep http_

```

### Content, permissions, and the SELinux trap

Create the directory and a test page with an accented word ("Serviço no ar" is Portuguese for "Service is up"):

```

    sudo mkdir -p /var/www/onion
    echo "<h1>Serviço no ar</h1>" | sudo tee /var/www/onion/index.html

```

The page is intentionally minimal, with no <meta charset>. That way, if the charset utf-8; line is missing from Nginx, you see the accent break. On a real site, also add <meta charset="utf-8"> to the HTML.

Now the question every Fedora user should ask: what is the SELinux context of that directory? Fedora's policy already labels /var/www(/.*)? as httpd_sys_content_t, and anything created inside it inherits the label. Check:

```

    ls -Zd /var/www/onion
    matchpathcon /var/www/onion

```

In my test, the directory and index.html were created with httpd_sys_content_t and with modes 755 and 644, with no changes on my part. You do not need semanage fcontext here. You only need it if you put the content outside /var/www, for example in /srv/onion.

The real SELinux trap on Fedora is mv. If you create index.html in your home directory and move it to /var/www/onion with mv, the file keeps its user_home_t label. Nginx returns 403 Forbidden even though the Unix permissions are correct, because SELinux does not let the Nginx process read a file with that label. With cp, the new file gets the label of its destination.

![][8]

If you get a 403, diagnose it with:

```

    sudo ausearch -m AVC -ts recent | audit2why

```

The output shows Nginx (httpd_t) being denied read access to a user_home_t file. It also offers a dangerous suggestion:

```

    Allow access by executing:
    # setsebool -P httpd_read_user_content 1

```

![][9]

DO NOT follow that suggestion. It lets Nginx read user content in general, just to work around one file with the wrong label. The problem is not the policy. It is the label. Fix it with:

```

    sudo restorecon -Rv /var/www/onion

```

To tell Unix permissions apart from SELinux, use:

```

    sudo -u nginx test -r /var/www/onion/index.html && echo "Unix OK" || echo "Unix blocked"
    namei -l /var/www/onion/index.html

```

The test command runs as the nginx user and checks only Unix permissions. If it prints "Unix OK" and Nginx still returns 403, the problem is SELinux. namei -l shows the permissions of every directory in the path. If any directory lacks x for the nginx user, access fails before SELinux even comes into play.

### Validate and start Nginx

Before starting nginx, test the configuration:

```

    sudo nginx -t

```

If the test passes, start the service:

```

    sudo systemctl enable --now nginx

```

Check which address Nginx is listening on:

```

    sudo ss -tlnp | grep nginx

```

The output must show only 127.0.0.1:8080. If 0.0.0.0:80 or [::]:80 appears, the default block in nginx.conf is still active.

![][10]

Test the content locally:

```

    curl -s http://127.0.0.1:8080/
    curl -sI http://127.0.0.1:8080/ | grep -i '^content-type'

```

The header must show Content-Type: text/html; charset=utf-8.

### The two lines in torrc

Add these lines to /etc/tor/torrc:

```

    HiddenServiceDir /var/lib/tor/onion_web/
    HiddenServicePort 80 127.0.0.1:8080

```

The first line tells Tor where to store the service's key and hostname. The second forwards port 80 of the .onion address to Nginx at 127.0.0.1:8080.

Do not create /var/lib/tor/onion_web/ by hand. Tor creates the directory itself, owned by toranon, with mode 700 and the SELinux label tor_var_lib_t inherited from /var/lib/tor.

Once Tor is running (next section), check with sudo ls -laZ /var/lib/tor/. In my test, onion_web showed up with toranon, drwx------, and system_u:object_r:tor_var_lib_t.

If you create the directory as root, Tor cannot use it and fails with Permission denied on the HiddenServiceDir. In that case, the fix is:

```

    sudo chown -R toranon:toranon /var/lib/tor/onion_web
    sudo chmod 700 /var/lib/tor/onion_web
    sudo restorecon -Rv /var/lib/tor/onion_web

```

Outside /var/lib/tor/, SELinux blocks Tor, which is the same role AppArmor plays on Debian. Keep the directory where it is.

### Start Tor and get the address

Start Tor and follow the log:

```

    sudo systemctl enable --now tor
    sudo journalctl -u tor -f

```

Wait for this line (then exit with Ctrl+C):

```

    Bootstrapped 100% (done): Done

```

This log is the first place to look whenever the service does not respond.

![][11]

When bootstrapping finishes, read the address:

```

    sudo cat /var/lib/tor/onion_web/hostname

```

The output is a 56-character address ending in .onion. This is your site's public address. Nobody assigned it to you. It is derived from the key Tor just generated.

### Test it

Use the SOCKS5 proxy that Tor opens on 127.0.0.1:9050:

```

    curl --socks5-hostname 127.0.0.1:9050 -s http://YOUR_ADDRESS.onion/

```

![][12]

The --socks5-hostname option makes Tor itself resolve the .onion name, instead of curl trying to resolve it through DNS.

You might try the better-known torsocks curl first. It fails with:

```

    curl: (6) Not resolving .onion address (RFC 7686)

```

This is not a problem with your service. RFC 7686 says .onion names must not be sent to DNS, and modern curl rejects the name before torsocks gets a chance to intercept it.

To test in a browser, install Tor Browser Launcher, which is in the Fedora repositories:

```

    sudo dnf install torbrowser-launcher

```

You can also download Tor Browser directly from the Tor Project website. The first time you publish a service its descriptor may take a minute to spread through the network. If the address does not open right away, wait a short time and try again.

### Back up the key

The address is the key. If you lose the /var/lib/tor/onion_web/ directory, you lose the address forever. There is no central registry and no way to recover it.

Make the backup with the file name stored in a variable and with umask 077, so the file is created with mode 600:

```

    BACKUP="/root/onion_web_backup_$(date +%Y%m%d).tar.gz"
    sudo bash -c "umask 077 && tar -czf '$BACKUP' -C /var/lib/tor onion_web"
    sudo ls -l "$BACKUP"

```

The ls output must show -rw-------.

![][13]

Avoid the shortcut sudo chmod 600 /root/onion_web_backup_*.tar.gz. Your shell expands the * as your regular user, before sudo runs, and your user cannot list /root. The command fails with chmod: cannot access '/root/onion_web_backup_*.tar.gz': No such file or directory, even though the backup exists. I ran into this in one of my tests, and the variable fixes it.

![][14]

Move the file to an offline location, such as an encrypted USB drive. Never put it in a Git repository or in the cloud: whoever has the key controls the address.

To restore the key, stop Tor, extract the file into /var/lib/tor/, fix the owner, mode, and context, and start Tor again:

```

    sudo systemctl stop tor
    sudo tar -xzf /root/onion_web_backup_YYYYMMDD.tar.gz -C /var/lib/tor
    sudo chown -R toranon:toranon /var/lib/tor/onion_web
    sudo chmod 700 /var/lib/tor/onion_web
    sudo restorecon -Rv /var/lib/tor/onion_web
    sudo systemctl start tor

```

I tested this by deleting the directory and restoring it, and the same .onion address came back. On the same machine, tar running as root already restores the owner and mode, and the directory inherits its label from /var/lib/tor, so the three fixes change nothing. They matter when you restore on another machine, where the toranon user may have a different UID and the file may have passed through places that change its label.

### Publish real content

To update the site, copy the files with cp, not mv:

```

    sudo cp -r ~/my-site/. /var/www/onion/
    sudo find /var/www/onion -type d -exec chmod 755 {} \;
    sudo find /var/www/onion -type f -exec chmod 644 {} \;

```

With cp, the files inherit the destination context. With mv, you are back to the user_home_t 403.

Before publishing images, strip their metadata. On Fedora, exiftool comes from the perl-Image-ExifTool package:

```

    sudo dnf install perl-Image-ExifTool
    exiftool -all= -overwrite_original image.jpg

```

Without -overwrite_original, exiftool keeps a copy with the metadata next to the original, named image.jpg_original, and you might publish that copy by accident.

### When things go wrong

Symptom | Cause | Fix
---|---|---
"server" directive is not allowed here | The default block's } was not commented out | Comment out the } too
ss shows 0.0.0.0:80 or [::]:80 | Default block still active in nginx.conf | Comment out the entire block
Broken accents in Tor Browser | Missing charset utf-8; in the server block | Add charset utf-8;
403 with correct Unix permissions | File moved from your home directory with mv (user_home_t) | sudo restorecon -Rv /var/www/onion
stat() ... (13: Permission denied) in error.log | A directory in the path lacks x | namei -l, then chmod 755
Tor does not start, Permission denied on HiddenServiceDir | Directory created as root | chown -R toranon:toranon, chmod 700, restorecon
curl: (6) Not resolving .onion | torsocks with modern curl | \--socks5-hostname 127.0.0.1:9050
chmod: cannot access '/root/...*' | Glob expanded by your regular user | Store the full file name in a variable

### Security: the minimum

Never set SocksPort 0.0.0.0: that opens the Tor proxy to the network and turns your machine into a proxy for anyone else. Never bind Nginx to any interface other than 127.0.0.1. Check with sudo ss -tlnp | grep nginx from time to time.

Hosting the .onion on a server that also serves public sites works for study or for a public mirror (like the BBC's), but not for anonymity: it ties the service to that server's IP address and identity. If anonymity is the goal, run the onion service on a machine that serves nothing else.

About TLS: Tor already encrypts the connection end to end, and the .onion address itself authenticates the service, because it is derived from the service's public key. Certificates for .onion addresses exist, but few certificate authorities issue them. To get started, HTTP is enough.

Tor hides the route, not you. Metadata, a personal email address, your writing style, and when you publish can all still identify you. Always keep the system up to date:

```

    sudo dnf upgrade --refresh

```

### Day-to-day cheat sheet

```

    sudo nginx -t && sudo systemctl reload nginx   # after editing Nginx
    sudo systemctl restart tor                     # after editing torrc
    sudo ss -tlnp | grep nginx                     # only 127.0.0.1 should appear
    sudo journalctl -u tor -n 20                   # last lines from Tor
    sudo cat /var/lib/tor/onion_web/hostname       # your address

```

reload applies the new configuration without dropping open connections, and running nginx -t first makes sure you never apply a broken configuration.

### Conclusion

The plumbing fits in two lines of torrc and one server block. What separates a tutorial that works from one that gets stuck halfway are three Fedora details: the default block hidden in nginx.conf, the SELinux context of your files, and the firewalld zone that leaves port 8080 open on Workstation and KDE Plasma Desktop. Once those are handled, the rest is the same on any distribution.

The Tor Project's official onion services documentation is at [community.torproject.org/onion-services][15]. If you get stuck on a step that is not covered here, leave a comment below.

_Tested on Fedora 45 (KDE Plasma Desktop, in a clean VM) with Tor 0.4.9.18 and Nginx 1.30.8, both from the Fedora repositories._

### AI statement

_I set up and tested the service myself on a clean Fedora 45 VM. Claude, an AI assistant, helped review and check the commands._

--------------------------------------------------------------------------------

via: https://fedoramagazine.org/hosting-a-tor-onion-service-with-nginx-on-fedora-linux/

作者：[Igor Giamoniano][a]
选题：[lujun9972][b]
译者：[译者ID](https://github.com/译者ID)
校对：[校对者ID](https://github.com/校对者ID)

本文由 [LCTT](https://github.com/LCTT/TranslateProject) 原创编译，[Linux中国](https://linux.cn/) 荣誉推出

[a]: https://fedoramagazine.org/author/igorgbr/
[b]: https://github.com/lujun9972
[1]: https://fedoramagazine.org/wp-content/uploads/2026/12/tor_onion-816x346.jpg
[2]: https://unsplash.com/@rubaitulazad?utm_source=unsplash&utm_medium=referral&utm_content=creditCopyText
[3]: https://unsplash.com/photos/a-white-dice-with-the-word-io-on-it-4PFySnPqAWo?utm_source=unsplash&utm_medium=referral&utm_content=creditCopyText
[4]: https://fedoramagazine.org/wp-content/uploads/2026/12/onion-fedora-00-firewalld-fedoraworkstation-zone.webp
[5]: https://fedoramagazine.org/wp-content/uploads/2026/12/onion-fedora-01-nginx-server-directive-error.webp
[6]: https://fedoramagazine.org/wp-content/uploads/2026/12/onion-fedora-08-tor-browser-accent-broken.webp
[7]: https://fedoramagazine.org/wp-content/uploads/2026/12/onion-fedora-07-tor-browser-accent-fixed.webp
[8]: https://fedoramagazine.org/wp-content/uploads/2026/12/onion-fedora-03-mv-user-home-t-403.webp
[9]: https://fedoramagazine.org/wp-content/uploads/2026/12/onion-fedora-04-audit2why-setsebool-suggestion.webp
[10]: https://fedoramagazine.org/wp-content/uploads/2026/12/onion-fedora-02-ss-nginx-loopback-only.webp
[11]: https://fedoramagazine.org/wp-content/uploads/2026/12/onion-fedora-05-tor-bootstrapped-100.webp
[12]: https://fedoramagazine.org/wp-content/uploads/2026/12/onion-fedora-06-curl-socks5-onion.webp
[13]: https://fedoramagazine.org/wp-content/uploads/2026/12/onion-fedora-10-backup-mode-600.webp
[14]: https://fedoramagazine.org/wp-content/uploads/2026/12/onion-fedora-09-chmod-glob-error.webp
[15]: https://community.torproject.org/onion-services/

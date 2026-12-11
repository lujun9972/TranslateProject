[#]: subject: "Introducing ipacta: A Lightweight Python Certificate Authority for FreeIPA"
[#]: via: "https://fedoramagazine.org/introducing-ipacta-a-lightweight-python-certificate-authority-for-freeipa/"
[#]: author: "Petr Sklenar https://fedoramagazine.org/author/psklenar/"
[#]: collector: "lujun9972/lctt-scripts-1705972010"
[#]: translator: " "
[#]: reviewer: " "
[#]: publisher: " "
[#]: url: " "

Introducing ipacta: A Lightweight Python Certificate Authority for FreeIPA
======

![][1]

Photo by [Towfiqu barbhuiya][2] on [Unsplash][3] (edited)

FreeIPA uses certificates for services such as HTTPS and LDAP. A certificate authority (CA) issues those certificates, signs them, and can revoke them later. FreeIPA has traditionally used Dogtag PKI for this work. Dogtag works, but it needs Java and Tomcat.

[Available in Fedora 45 and Rawhide][4], ipacta is a Python CA that can replace Dogtag without Java or Tomcat. When you request a certificate for an internal HTTPS service through FreeIPA, ipacta signs it.
NOTE: Test Day (15-17 December, 2026 for Fedora 46) See details in this article.

### What changes, and what does not

ipacta replaces only the CA. FreeIPA identity and authentication stay the same. The CA still issues, revokes, and reports certificate status. The software behind it is different.

The [Python code][5] signs with the cryptography library and stores certificates in LDAP. Without Java and Tomcat, each CA host has fewer runtimes to install and maintain.

### Lab setup

Use a disposable Fedora 45+ VM with a snapshot. Do NOT use a production system. Set a real FQDN (not localhost) and put it in /etc/hosts with a real IP. Example for 192.0.2.10:

```

    sudo hostnamectl set-hostname master.ipa.test
    # Replace 192.0.2.10 with this VM's address (e.g. hostname -I).
    echo '192.0.2.10 master.ipa.test' | sudo tee -a /etc/hosts

```

Do not put master.ipa.test on the 127.0.0.1 or ::1 lines. FreeIPA rejects a hostname that points only to localhost.

Install FreeIPA and ipacta, then run the usual server setup. The ipacta package provides pki-ca, so FreeIPA can use it instead of Dogtag—if Dogtag's pki-ca is not installed instead:

```

    sudo dnf install -y freeipa-server ipacta
    rpm -q --whatprovides pki-ca   # should report ipacta
    sudo ipa-server-install

```

Answer the installer prompts, or use an unattended lab install with your realm, domain, hostname, and passwords. The installer may still say "Dogtag". The systemd unit is still called pki-tomcatd@pki-tomcat for FreeIPA compatibility, but it does not run Tomcat or Java. Check that ipacta is running:

```

    systemctl status pki-tomcatd@pki-tomcat
    # Description: ipacta service
    # Main process: python3 -m ipacta.server

```

For other CA setups, such as an externally signed CA certificate, see the [ipacta installation docs][6]. After installation, verify the CA certificates, then get a Kerberos ticket:

```

    sudo ipacta-verify-certs
    kinit admin

```

ipacta-verify-certs checks the CA stack certificates. It does not issue a service certificate.

When a service needs a certificate, FreeIPA sends the request to ipacta over a Dogtag-compatible REST API. ipacta uses a [certificate profile][7] (key type, validity, extensions), signs the certificate, and stores it in LDAP. For a web service, the Subject Alternative Name (SAN) must include the hostname clients use.

Issue a test HTTPS service certificate and inspect it. Without DNS for the test hostname, --force skips DNS checks:

```

    HOST=web.ipa.test

    ipa host-add "$HOST" --force
    ipa service-add "HTTP/$HOST" --force

    openssl req -new -newkey rsa:2048 -nodes \
      -keyout service.key -out service.csr \
      -subj "/CN=$HOST" \
      -addext "subjectAltName=DNS:$HOST"

    ipa cert-request service.csr \
      --principal="HTTP/$HOST" \
      --profile-id=caIPAserviceCert \
      --certificate-out=service.pem

    openssl x509 -in service.pem -noout \
      -subject -issuer -serial -dates -ext subjectAltName

```

Check that the subject, SAN, and dates match your request and the caIPAserviceCert profile. This only checks the certificate file. Trust-chain checks are separate. If the host already exists, ipa cert-request --add can create the service principal for you.

### Renewal with certmonger

FreeIPA's [existing certificate commands and certmonger][5] still work through the same API. If automatic renewal is set up, certmonger watches expiry and requests a new certificate.

The example above does not configure an HTTPS service or automatic renewal. For a separate renewal exercise, use a lab HTTPS service with certmonger-managed renewal. Compare the certificate's serial and expiry before and after renewal. Then check that the running HTTPS service shows the new certificate. A new file on disk is not enough if the service did not reload it.

Compatibility has limits. Some custom profiles need plugins that ipacta does not have; see the [Dogtag differences][8]. Having the package does not mean an existing Dogtag install migrates by itself.

### Revocation and the audit log

After you revoke a certificate, you need more than a status change. ipacta 0.1.1's [audit code][9] writes those events to the ipacta journal namespace.

Revoke a test certificate, then check the CA server log:

```

    sudo journalctl --namespace=ipacta -e

```

Look for CERT_STATUS_CHANGE_REQUEST_PROCESSED and match the serial to your test certificate. Audit serials are decimal; OpenSSL shows hex. Add SYSLOG_IDENTIFIER=ipacta-audit if you want audit lines only.

### What else to try

After the basic flow above, try these in your own lab:

  * **CA installation variants:** compare a self-signed CA with one signed by an external CA. See the [installation docs][6].
  * **Profiles and permissions:** try one allowed and one blocked service request. Compare the result with your CA access rules.
  * **Replicas:** add a replica with the CA role, request a certificate through it, and inspect the result.
  * **Recovery:** in an isolated lab, stop the CA, try a request, start it again, and retry. Compare the client error with the server logs.



### Test Day (15-17 December)

Join FreeIPA and Fedora Quality on **December 15-17, 2026** , for Fedora 46 testing. See the [Test Day wiki][10] for setup: a server and client, ideally with a replica. Use disposable VMs and snapshots, not production systems.

Pick cases and record pass/fail in the [TestDays app][11]. Report ipacta bugs [upstream][12]. Report Fedora packaging or integration bugs in [Bugzilla][13]. Include versions, topology, steps, and logs with secrets removed. Link the bug in your result.

Help is available at [#test-day:fedoraproject.org on Matrix][14].

### _AI usage_

_Codex helped with drafting and revisions. Technical checks and final edits are by the author._

--------------------------------------------------------------------------------

via: https://fedoramagazine.org/introducing-ipacta-a-lightweight-python-certificate-authority-for-freeipa/

作者：[Petr Sklenar][a]
选题：[lujun9972][b]
译者：[译者ID](https://github.com/译者ID)
校对：[校对者ID](https://github.com/校对者ID)

本文由 [LCTT](https://github.com/LCTT/TranslateProject) 原创编译，[Linux中国](https://linux.cn/) 荣誉推出

[a]: https://fedoramagazine.org/author/psklenar/
[b]: https://github.com/lujun9972
[1]: https://fedoramagazine.org/wp-content/uploads/2026/12/ipacta-816x345.jpg
[2]: https://unsplash.com/@towfiqu999999?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash
[3]: https://unsplash.com/photos/a-golden-padlock-sitting-on-top-of-a-keyboard-FnA5pAzqhMM?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash
[4]: https://packages.fedoraproject.org/pkgs/ipacta/ipacta/
[5]: https://forge.fedoraproject.org/freeipa/ipacta/src/tag/v0.1.1/README.md
[6]: https://forge.fedoraproject.org/freeipa/ipacta/src/branch/main/doc/installation.md
[7]: https://forge.fedoraproject.org/freeipa/ipacta/src/tag/v0.1.1/doc/overview.md
[8]: https://forge.fedoraproject.org/freeipa/ipacta/src/branch/main/doc/dogtag-differences.md
[9]: https://forge.fedoraproject.org/freeipa/ipacta/src/tag/v0.1.1/src/ipacta/audit.py
[10]: https://fedoraproject.org/wiki/Test_Day:2026-12-17_FreeIPA_ipacta
[11]: https://testdays.fedoraproject.org/testday/33
[12]: https://forge.fedoraproject.org/freeipa/ipacta/issues
[13]: https://bugzilla.redhat.com/enter_bug.cgi?product=Fedora
[14]: https://chat.fedoraproject.org/#/room/#test-day:fedoraproject.org

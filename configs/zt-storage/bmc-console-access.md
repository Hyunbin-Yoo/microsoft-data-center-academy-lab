# Reaching the ZT server's console through its BMC

The ZT storage server's BMC (AMI MegaRAC, firmware 2.21) provides its remote console as a Java Web Start application, JViewer. Current browsers and Java versions refuse to run it, because it is served over plain HTTP, signed with an expired certificate, and uses signature algorithms Java now blocks. I wrote a step-by-step guide so the cohort could use it. This is a summary of that guide.

## Steps

1. **Install Java 8** (Oracle JRE 8) on the admin laptop. JViewer needs Java Web Start, which newer Java releases no longer include.
2. **Allow the BMC only.** In the Java Control Panel, under Security, add the BMC's address (`http://192.168.0.99`) to the Exception Site List.
3. **Relax certificate checks.** Under Advanced, turn off the mixed-code verification and the revocation checks for signed code and TLS certificates. The BMC's certificates can't pass them.
4. **Re-allow the legacy algorithms.** As administrator, edit `lib/security/java.security` in the JRE and comment out the `jdk.certpath.disabledAlgorithms` and `jdk.jar.disabledAlgorithms` entries. These block MD5, SHA-1 and small RSA keys, which the JViewer JAR is signed with.
5. **Launch the console.** In the BMC's web interface go to Remote Control → Console Redirection → Java Console, run the downloaded `jviewer.jnlp`, and accept the security warning about the expired certificate.
6. **Revert** every change above once the console session is done.

## Why it's acceptable here, and what I'd tighten

The changes were made on one admin laptop, with the BMC reachable only on the management plane behind WireGuard, and were reverted after use. Steps 3 and 4 still turn off protection for every Java application on that machine while they're in effect, not just for JViewer. A tighter approach would be to remove only the specific entries JViewer trips over instead of whole lines, and to run Java 8 in a dedicated VM used only for out-of-band access.

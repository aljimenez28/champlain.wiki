<h2>Objective</h2>
<p>
The objective of this lab was to verify network connectivity on a Rocky Linux virtual machine,
install and run an Apache web server, and confirm successful content delivery by serving both
the default Apache page and a custom HTML page.
</p>

<h2>Key Topics Covered</h2>
<ul>
  <li>Virtual machine network configuration</li>
  <li>Apache (httpd) installation and service management</li>
  <li>Linux file navigation and basic HTML</li>
  <li>Firewall configuration for HTTP traffic</li>
</ul>

<h2>Important Commands</h2>

<ul>
  <li>
    <code>ip addr</code><br>
    Displays the system’s network interfaces and assigned IP addresses.
  </li>

  <li>
    <code>ping -c1 google.com</code><br>
    Sends a single network request to confirm internet connectivity.
  </li>

  <li>
    <code>dnf install -y httpd</code><br>
    Installs the Apache web server package using the DNF package manager.
  </li>

  <li>
    <code>systemctl start httpd</code><br>
    Starts the Apache web server service.
  </li>

  <li>
    <code>firewall-cmd --add-port=80/tcp</code><br>
    Opens TCP port 80 to allow HTTP traffic through the firewall.
  </li>

  <li>
    <code>cd /var/www/html</code><br>
    Navigates to Apache’s default web document root directory.
  </li>

  <li>
    <code>vi index.html</code><br>
    Opens or creates the main web page file for editing.
  </li>

  <li>
    <code>lynx http://&lt;server-ip&gt;</code><br>
    Uses a text-based web browser to confirm the web server is serving content.
  </li>
</ul>


<h2>Challenge Faced</h2>
<p>
The virtual machine initially failed to obtain an IPv4 address, which prevented internet access
and Apache installation. The issue was caused by the network adapter being bridged to a LAN
network from a different class instead of the correct WAN network.
</p>

<h2>Resolution</h2>
<p>
After correcting the network bridge and rebooting the VM, the system successfully obtained an IP
address and Apache functioned as expected.
</p>

<h2>Verification</h2>
<p>
Apache was verified using both the default test page and a custom <code>index.html</code> file.
The web page successfully loaded via a browser using the server IP address.
</p>

<h2>Conclusion</h2>
<p>
This lab confirmed a working Apache installation on Rocky Linux and reinforced the importance
of proper VM networking and basic Linux command line skills.
</p>

</body>
</html>

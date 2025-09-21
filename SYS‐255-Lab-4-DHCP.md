## Objective
Install and configure an ISC DHCP server on Rocky Linux to provide dynamic IP addresses to Windows clients.  
Verify operation with logs, Wireshark captures, and lease-time changes.

---

## Key Steps &amp; Commands

### 1. Connect to DHCP Server
- Used **PuTTY** from AD01 to SSH into the Rocky Linux VM:
  ```bash
  ssh alejandra@dhcp01.alejandra.local
</code></pre>
<h3>2. Install and Prepare DHCP</h3>
<pre><code class="language-bash">sudo yum install dhcp
sudo -i                     # elevate to root
</code></pre>
<ul>
<li>
<p>Backed up the default config:</p>
<pre><code class="language-bash">cp /etc/dhcp/dhcpd.conf /etc/dhcp/dhcpd.conf.bak
</code></pre>
</li>
</ul>
<h3>3. Edit DHCP Configuration</h3>
<ul>
<li>
<p>Opened the config file:</p>
<pre><code class="language-bash">sudo vi /etc/dhcp/dhcpd.conf
</code></pre>
</li>
<li>
<p>Final working configuration:</p>
<pre><code class="language-conf">default-lease-time 3600;
max-lease-time 14400;

subnet 10.0.5.0 netmask 255.255.255.0 {
    option routers 10.0.5.2;
    option subnet-mask 255.255.255.0;
    option domain-name "alejandra.local";
    option domain-name-servers 10.0.5.5;
    range 10.0.5.101 10.0.5.125;
}
</code></pre>
</li>
</ul>
<h3>4. Test &amp; Start the Service</h3>
<ul>
<li>
<p>Validate syntax:</p>
<pre><code class="language-bash">sudo dhcpd -t -cf /etc/dhcp/dhcpd.conf
</code></pre>
</li>
<li>
<p>Start and enable service:</p>
<pre><code class="language-bash">sudo systemctl start dhcpd
sudo systemctl status dhcpd
sudo systemctl enable dhcpd
</code></pre>
</li>
</ul>
<h3>5. Configure Firewall</h3>
<pre><code class="language-bash">sudo firewall-cmd --add-service=dhcp --permanent
sudo firewall-cmd --reload
sudo firewall-cmd --list-all   # confirm 'dhcp' is listed
</code></pre>
<h3>6. Configure Client</h3>
<ul>
<li>
<p>On <strong>wks01</strong>, set the network adapter to <strong>Obtain an IP address automatically</strong>.</p>
</li>
<li>
<p>Verified lease with:</p>
<pre><code class="language-powershell">ipconfig /all
</code></pre>
<ul>
<li>
<p>Received IP <code inline="">10.0.5.101</code>, Gateway <code inline="">10.0.5.2</code>, DHCP Server <code inline="">10.0.5.3</code>.</p>
</li>
</ul>
</li>
</ul>
<h3>7. Verify Server Logs</h3>
<pre><code class="language-bash">sudo cat /var/log/messages | grep -i wks01-alejandra
</code></pre>
<ul>
<li>
<p>Confirmed the DHCPOFFER, DHCPREQUEST, and DHCPACK messages.</p>
</li>
</ul>
<h3>8. Wireshark Capture</h3>
<ul>
<li>
<p>Captured the 4-message DHCP handshake (Discover, Offer, Request, Ack) on WKS01 during <code inline="">ipconfig /release</code> and <code inline="">ipconfig /renew</code>.</p>
</li>
</ul>
<hr>
<h2>Problems &amp; Solutions</h2>

Problem | Cause | Solution
-- | -- | --
Unit dhcp.service not found | Used wrong service name | Correct service name is dhcpd
Job for dhcpd.service failed… expecting left brace | Used ( instead of { in subnet declaration | Edited config to use {
range declaration not allowed here | Missing closing brace/semicolon | Added } and ;
Permission denied when viewing config | File owned by root | Ran commands with sudo
Lease times not updating | Needed to add lease lines outside subnet | Added default-lease-time and max-lease-time at top of file


<hr>
<h2>Important Tips</h2>
<ul>
<li>
<p><strong>Always run</strong> <code inline="">sudo dhcpd -t -cf /etc/dhcp/dhcpd.conf</code> <strong>before</strong> starting the service to catch syntax errors.</p>
</li>
<li>
<p>Every line inside the subnet block needs a <strong>semicolon</strong>.</p>
</li>
<li>
<p>Use <strong>sudo</strong> for reading or editing <code inline="">/etc/dhcp/dhcpd.conf</code>.</p>
</li>
<li>
<p>Remember to open the firewall and reload rules or clients will not receive offers.</p>
</li>
<li>
<p>Verify client leases with <code inline="">ipconfig /all</code> and server logs with <code inline="">grep</code>.</p>
</li>
</ul>
<hr>
<h2>Reflection</h2>
<p>This lab reinforced the importance of careful syntax in configuration files and the value of testing (<code inline="">dhcpd -t</code>) before starting a service.<br>
It also highlighted common DHCP troubleshooting steps such as checking logs, firewall rules, and lease times on both server and client sides.</p>
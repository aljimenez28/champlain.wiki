<h3>Overview</h3>
<p>The purpose of this section of the lab was to join the Linux server web01 to the Active Directory domain and authenticate using an Active Directory account. Once joined, Linux authentication becomes centralized and users can log in using their domain credentials instead of local accounts.</p>
<hr>
<h3>Objectives</h3>
<ul>
<li>
<p>Install required packages to support domain joining</p>
</li>
<li>
<p>Configure DNS so Linux can locate the domain controller</p>
</li>
<li>
<p>Join web01 to the domain using realmd</p>
</li>
<li>
<p>Validate that login using Active Directory credentials works</p>
</li>
<li>
<p>Confirm the computer object appears in Active Directory Users and Computers</p>
</li>
</ul>
<hr>
<h3>Steps Completed</h3>
<h4>1. Confirmed DNS configuration</h4>
<p>Linux must use the Domain Controller as its DNS resolver. Originally, I incorrectly configured DNS to <code inline="">10.0.5.5</code>, but after troubleshooting I discovered AD02 was actually <code inline="">10.0.5.6</code>.</p>
<p>Commands used to update DNS:</p>
<pre><code>sudo nano /etc/resolv.conf
nameserver 10.0.5.6
</code></pre>
<p>Then I made DNS persistent:</p>
<pre><code>nmcli connection modify "Wired connection 1" ipv4.dns "10.0.5.6"
nmcli connection modify "Wired connection 1" ipv4.ignore-auto-dns yes
nmcli connection up "Wired connection 1"
</code></pre>
<p>Tested reverse lookup:</p>
<pre><code>nslookup 10.0.5.10
</code></pre>
<p>The output showed the hostname which satisfied part of Deliverable 1.</p>
<hr>
<h4>2. Installed required components for joining the domain</h4>
<p>Packages installed:</p>
<pre><code>sudo dnf install realmd samba samba-common oddjob oddjob-mkhomedir sssd -y
</code></pre>
<p>These packages enable realm discovery, Kerberos authentication, and automatic home directory creation on domain login.</p>
<hr>
<h4>3. Discovered the Active Directory domain</h4>
<pre><code>realm discover alejandra.local
</code></pre>
<p>Output confirmed the domain controller responded and could be joined.</p>
<hr>
<h4>4. Joined the domain</h4>
<pre><code>sudo realm join --user=alejandra.jimenez-ad alejandra.local
</code></pre>
<p>After entering the domain Administrator password, the join completed successfully.</p>
<p>Verified the join:</p>
<pre><code>realm list
</code></pre>
<p>The output confirmed the system was now a kerberos member and part of the domain.</p>
<hr>
<h4>5. Tested login using Active Directory credentials</h4>
<p>Used PuTTY to SSH into web01 using a domain account:</p>
<pre><code>ssh alice@alejandra.local@web01-alejandra
</code></pre>
<p>or</p>
<pre><code>ssh alejandra.local\\alice@10.0.5.10
</code></pre>
<p>Then verified:</p>
<pre><code>id
whoami
pwd
</code></pre>
<p>The output showed the domain username, correct UID and GID, and that the home directory was automatically created in <code inline="">/home/</code> which confirms SSSD and oddjob are functioning.</p>
<hr>
<h4>6. Verified computer object appeared in Active Directory</h4>
<p>On AD02:<br>
Server Manager<br>
Tools<br>
Active Directory Users and Computers<br>
Computers container</p>
<p>web01 appeared as a domain joined computer which completed Deliverable 7.</p>
<hr>
<h3>Problems Encountered and Solutions</h3>

Problem | Cause | Solution
-- | -- | --
Cannot resolve internal DNS records | DNS pointed to wrong IP (10.0.5.5) | Corrected to AD02 IP (10.0.5.6) and updated resolv.conf and nmcli settings
nslookup failed to resolve private IP | Using public DNS (8.8.8.8) which does not resolve private networks | Pointed DNS to domain controller then created A and PTR record in AD DNS
Domain join failed initially | Missing realmd and SSSD packages | Installed required packages through dnf
Reverse lookup for web01 did not work | PTR record not auto created | Re created A record in DNS and checked the box to create PTR record


<hr>
<h3>Key Commands Used</h3>
<pre><code>sudo dnf install realmd samba samba-common oddjob oddjob-mkhomedir sssd -y
nmcli connection modify "Wired connection 1" ipv4.dns "10.0.5.6"
realm discover sys255.local
sudo realm join --user=Administrator sys255.local
realm list
id
whoami
pwd
</code></pre>
<hr>
<h3>Final Result</h3>
<p>web01 successfully joined the Active Directory domain.<br>
I can now authenticate over SSH using a domain user account, and the computer object appears in ADUC. This completes Deliverables 6 and 7.</p>
<hr>
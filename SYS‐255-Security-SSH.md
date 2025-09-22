## Objective
Disable SSH login for the root account on the **dhcp01** Rocky Linux server to prevent brute-force attacks against the known UID 0 (root) account.

---

## Steps Taken
1. **Connected to dhcp01 via SSH**  
   - Used PuTTY from **wks01** to SSH into the `dhcp01` VM as a regular user with `sudo` privileges.

2. **Edited the SSH Daemon Configuration**
   ```bash
   sudo vi /etc/ssh/sshd_config
</code></pre>
<ul>
<li>
<p>Located the line:</p>
<pre><code>PermitRootLogin prohibit-password
</code></pre>
</li>
<li>
<p>Changed it to:</p>
<pre><code>PermitRootLogin no
</code></pre>
</li>
<li>
<p>Removed any <code inline="">#</code> to ensure the line was active.</p>
</li>
</ul>
<ol start="3">
<li>
<p><strong>Restarted the SSH Service</strong></p>
<pre><code class="language-bash">sudo systemctl restart sshd
sudo systemctl status sshd
</code></pre>
<ul>
<li>
<p>Confirmed the service was <strong>active (running)</strong> with the new configuration.</p>
</li>
</ul>
</li>
<li>
<p><strong>Tested Root Login</strong></p>
<pre><code class="language-bash">ssh root@&lt;dhcp01_IP&gt;
</code></pre>
<ul>
<li>
<p>Attempted to log in as root from another PuTTY session.</p>
</li>
<li>
<p>Received <strong>Authentication failure</strong>, proving that remote root login is blocked.</p>
</li>
</ul>
</li>
<li>
<p><strong>Verified in Logs</strong></p>
<ul>
<li>
<p>Triggered a failed root login attempt to generate log entries.</p>
</li>
<li>
<p>Checked system logs:</p>
<pre><code class="language-bash">sudo journalctl -u sshd --since "5 minutes ago"
sudo lastb
</code></pre>
</li>
<li>
<p>Captured screenshots showing the denied login.</p>
</li>
</ul>
</li>
</ol>
<hr>
<h2>Key Commands Reference</h2>
<pre><code class="language-bash">sudo vi /etc/ssh/sshd_config   # Edit SSH daemon configuration
sudo systemctl restart sshd    # Apply changes
sudo systemctl status sshd     # Confirm service is running
ssh root@&lt;IP&gt;                  # Test root login
sudo journalctl -u sshd         # View SSH-related journal entries
sudo lastb                       # View failed login attempts
</code></pre>
<hr>
<h2>Log File Differences</h2>

Log Source | Purpose
-- | --
/var/log/btmp | A binary log that records failed login attempts (any service). View with lastb. Good for auditing brute-force or unauthorized access attempts.
journalctl -u sshd | A systemd journal showing all sshd service events (both successful and failed). Use journalctl to filter by time, service, or priority.


<p><em>In short: <code inline="">/var/log/btmp</code> is focused on failed logins, while <code inline="">journalctl -u sshd</code> provides a complete timeline of SSH daemon activity.</em></p>
<hr>
<h2>Outcome</h2>
<p>Remote root access through SSH is now <strong>fully disabled</strong> on dhcp01. Even with the correct password, the SSH daemon rejects all root login attempts, protecting the system from password-guessing attacks.</p>

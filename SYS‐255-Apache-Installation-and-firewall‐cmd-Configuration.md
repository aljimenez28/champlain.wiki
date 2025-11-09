<h3>Overview</h3>
<p>The purpose of this section of the lab was to install and configure the Apache web server on web01, allow web traffic through the firewall, replace the default Apache test page with a custom HTML page, and validate that the server is reachable from a workstation using a browser.</p>
<hr>
<h3>Objectives</h3>
<ul>
<li>
<p>Install and start Apache (httpd)</p>
</li>
<li>
<p>Open HTTP and HTTPS services in firewalld</p>
</li>
<li>
<p>Verify web01 can serve webpages</p>
</li>
<li>
<p>Replace the default page with a custom index.html file</p>
</li>
<li>
<p>Install PHP and display a PHP test page</p>
</li>
</ul>
<hr>
<h3>Steps Completed</h3>
<h4>1. Installed Apache (httpd)</h4>
<p>On web01, I installed Apache using dnf:</p>
<pre><code>sudo dnf install httpd -y
</code></pre>
<p>Enabled and started the service:</p>
<pre><code>sudo systemctl enable httpd
sudo systemctl start httpd
</code></pre>
<p>Verified Apache was running:</p>
<pre><code>sudo systemctl status httpd
</code></pre>
<hr>
<h4>2. Configured the firewall</h4>
<p>By default, firewalld blocks HTTP and HTTPS traffic. The following commands permanently opened those services:</p>
<pre><code>sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --add-service=https
sudo firewall-cmd --reload
</code></pre>
<p>To verify the change, I ran:</p>
<pre><code>sudo firewall-cmd --list-all
</code></pre>
<p>The expected output shows http and https under services.</p>
<hr>
<h4>3. Verified Apache connection from a workstation</h4>
<p>From AD02, I opened a browser and entered the hostname or IP of web01:</p>
<pre><code>http://web01-alejandra
</code></pre>
<p>or</p>
<pre><code>http://10.0.5.10
</code></pre>
<p>The default Apache test page appeared, confirming that the web server was reachable.</p>
<p>This completed Deliverable 3.</p>
<hr>
<h4>4. Replaced the default page with a custom index.html</h4>
<p>Apache shows a default welcome page until the file below is removed:</p>
<pre><code>sudo rm -f /etc/httpd/conf.d/welcome.conf
</code></pre>
<p>Created a custom web page:</p>
<pre><code>sudo nano /var/www/html/index.html
</code></pre>
<p>Inserted:</p>
<pre><code class="language-html">&lt;h1&gt;Welcome to web01-alejandra&lt;/h1&gt;
&lt;p&gt;Apache is successfully running.&lt;/p&gt;
</code></pre>
<p>Refreshing the browser now displays the custom HTML page instead of the default Apache test page.</p>
<p>This completed Deliverable 4.</p>
<hr>
<h4>5. Installed PHP and tested PHP rendering</h4>
<p>Installed PHP:</p>
<pre><code>sudo dnf install php -y
sudo systemctl restart httpd
</code></pre>
<p>Created a PHP test file:</p>
<pre><code>sudo nano /var/www/html/info.php
</code></pre>
<p>Inserted:</p>
<pre><code class="language-php">&lt;?php
echo "&lt;h1&gt;This is Deliverable 5&lt;/h1&gt;";
echo "&lt;p&gt;Hostname: " . gethostname() . "&lt;/p&gt;";
phpinfo();
?&gt;
</code></pre>
<p>Viewing:</p>
<pre><code>http://web01-alejandra/info.php
</code></pre>
<p>The browser displayed both the custom output and detailed PHP configuration, proving the PHP module was active.</p>
<hr>
<h3>Problems Encountered and Solutions</h3>

Problem | Cause | Solution
-- | -- | --
Could not write index.html or info.php at first | File path was misspelled | Corrected the spelling of /var/www/html and saved again
Browser still showed default Apache page | welcome.conf was not deleted | Removed /etc/httpd/conf.d/welcome.conf and refreshed page
PHP file not served initially | Apache needed a restart after PHP install | Ran systemctl restart httpd


<hr>
<h3>Key Commands Used</h3>
<pre><code>sudo dnf install httpd -y
sudo systemctl enable httpd
sudo systemctl start httpd

sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --add-service=https
sudo firewall-cmd --reload

sudo rm -f /etc/httpd/conf.d/welcome.conf
nano /var/www/html/index.html

sudo dnf install php -y
sudo systemctl restart httpd
nano /var/www/html/info.php
</code></pre>
<hr>
<h3>Final Result</h3>
<p>Apache is installed, configured, and serving custom content. Firewall rules were adjusted to allow HTTP and HTTPS traffic. PHP was installed and tested successfully. The workstation can reach the web server by hostname and IP.</p>
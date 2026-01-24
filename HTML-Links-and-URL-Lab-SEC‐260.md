<h2>Lab Overview</h2>

<p>
In this lab I configured an Apache web server on Rocky Linux and built a small multi page website using HTML.
The goal was to practice working inside the Apache document root, creating directories, writing HTML files using vim,
and implementing both relative and absolute links.
The lab also involved troubleshooting Apache access issues and understanding how URLs map to filesystem paths.
</p>

<h2>Objectives</h2>

<ol>
<li>Create a directory structure inside the Apache document root</li>
<li>Create simple HTML pages using vim</li>
<li>Implement relative links between pages</li>
<li>Implement absolute links using full URLs</li>
<li>Verify pages using curl and a web browser</li>
<li>Capture screenshots for required deliverables</li>
</ol>

<h2>Environment</h2>

<p>
Operating System: Rocky Linux<br>
Web Server: Apache httpd<br>
Document Root: /var/www/html<br>
Text Editor: vim
</p>

<h2>Directory Structure</h2>

<p>
The following directory structure was created inside the Apache web root.
</p>

<pre>
/var/www/html
  about
    index.html
  specials
    index.html
  locations
    index.html
    Montreal
      index.html
    Detroit
      index.html
    Berlin
      index.html
    Burlington
      index.html
</pre>

<h2>Steps Performed</h2>

<h3>1. Verify Apache Is Running</h3>

<pre>
sudo systemctl status httpd
</pre>

<p>
Apache showed an active running status and was listening on port 80.
</p>

<h3>2. Create Directories</h3>

<pre>
sudo mkdir -p /var/www/html/about
sudo mkdir -p /var/www/html/specials
sudo mkdir -p /var/www/html/locations
sudo mkdir -p /var/www/html/locations/Montreal
sudo mkdir -p /var/www/html/locations/Detroit
sudo mkdir -p /var/www/html/locations/Berlin
sudo mkdir -p /var/www/html/locations/Burlington
</pre>

<h3>3. Create HTML Pages</h3>

<p>
Each directory contains an index.html file created using vim.
</p>

<pre>
sudo vim /var/www/html/about/index.html
</pre>

<p>
Basic HTML structure used for each page.
</p>

<pre>
&lt;html&gt;
&lt;head&gt;
&lt;title&gt;
About
&lt;/title&gt;
&lt;/head&gt;
&lt;body&gt;
&lt;h1&gt;About&lt;/h1&gt;
&lt;p&gt;Welcome to the About page.&lt;/p&gt;

&lt;p&gt;
Relative link to Specials:
&lt;a href="../specials/"&gt;Specials&lt;/a&gt;
&lt;/p&gt;

&lt;p&gt;
Absolute link to Locations:
&lt;a href="http://10.0.17.11/locations/"&gt;Locations&lt;/a&gt;
&lt;/p&gt;

&lt;/body&gt;
&lt;/html&gt;
</pre>

<h3>4. Implement Relative and Absolute Links</h3>

<p>
Relative links were used to navigate between directories based on their position in the filesystem.
</p>

<pre>
&lt;a href="../specials/"&gt;Specials&lt;/a&gt;
</pre>

<p>
Absolute links used the server IP address and always pointed to a fixed location from the web root.
</p>

<pre>
&lt;a href="http://10.0.17.11/locations/"&gt;Locations&lt;/a&gt;
</pre>

<h3>5. Set Permissions</h3>

<pre>
sudo chmod 755 /var/www/html
sudo chmod 755 /var/www/html/about
sudo chmod 755 /var/www/html/specials
sudo chmod 755 /var/www/html/locations
sudo find /var/www/html -type f -exec chmod 644 {} \;
</pre>

<h3>6. Verify Pages Using curl</h3>

<pre>
curl http://localhost/about/
curl http://localhost/specials/
curl http://localhost/locations/
</pre>

<p>
Successful HTML output confirmed that Apache was serving the pages correctly.
</p>

<h2>Important Commands Used</h2>

<ul>
<li>systemctl status httpd</li>
<li>mkdir -p</li>
<li>vim</li>
<li>chmod</li>
<li>tree /var/www/html</li>
<li>curl http://localhost</li>
<li>cat index.html</li>
<li>restorecon -Rv /var/www/html</li>
</ul>

<h2>Problems Encountered and Solutions</h2>

<h3>403 Forbidden Errors</h3>

<p>
Some pages initially returned a 403 forbidden error.
This was caused by SELinux enforcing incorrect security contexts on web files.
</p>

<p>
Solution:
</p>

<pre>
sudo restorecon -Rv /var/www/html
</pre>

<h3>Root URL Did Not Load</h3>

<p>
The root URL did not load while subdirectories worked correctly.
This occurred because Apache requires an index.html file in the document root.
</p>

<p>
Understanding this behavior helped explain why subdirectories loaded successfully.
</p>

<h3>Inconsistent Link Behavior</h3>

<p>
A locations link worked from one page but not another.
The issue was traced to URL formatting and browser caching.
The locations page itself returned a 200 OK response when tested directly.
</p>

<h2>Deliverables Completed</h2>

<ol>
<li>Screenshot of the directory structure using tree</li>
<li>Screenshot of HTML code showing both relative and absolute links</li>
</ol>

<h2>Conclusion</h2>

<p>
This lab reinforced how Apache serves files from the document root, how directory based websites are structured,
and how relative and absolute links function differently.
It also provided hands on experience troubleshooting real Apache access issues on Rocky Linux.
</p>

</body>
</html>

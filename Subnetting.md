CIDR Notation | Subnet Mask | # of Subnets (if borrowing) | # of Hosts per Subnet | Block Size
-- | -- | -- | -- | --
/24 | 255.255.255.0 | 1 | 254 | 1
/25 | 255.255.255.128 | 2 | 126 | 128
/26 | 255.255.255.192 | 4 | 62 | 64
/27 | 255.255.255.224 | 8 | 30 | 32
/28 | 255.255.255.240 | 16 | 14 | 16
/29 | 255.255.255.248 | 32 | 6 | 8
/30 | 255.255.255.252 | 64 | 2 | 4
/31* | 255.255.255.254 | 128 | 0 or 2 (special case) | 2
/32 | 255.255.255.255 | Host only | 1 (only the device) | 1

**How to Quickly Calculate Subnet Ranges:</h1>**
<ol>
<li>
<p>Find the <strong>Block Size</strong>.</p>
</li>
<li>
<p>Start at 0 and add the block size each time.</p>
</li>
<li>
<p>Example for /26 (<code inline="">block size 64</code>):</p>
<ul>
<li>
<p>Subnets: <code inline="">0</code>, <code inline="">64</code>, <code inline="">128</code>, <code inline="">192</code></p>
</li>
<li>
<p>Ranges:</p>
<ul>
<li>
<p><code inline="">192.168.1.0 – 192.168.1.63</code></p>
</li>
<li>
<p><code inline="">192.168.1.64 – 192.168.1.127</code></p>
</li>
<li>
<p><code inline="">192.168.1.128 – 192.168.1.191</code></p>
</li>
<li>
<p><code inline="">192.168.1.192 – 192.168.1.255</code></p>
</li>
</ul>
</li>
</ul>
</li>
</ol>
<hr>
<h1>Example IP Subnetting in Action</h1>
<p><strong>Given</strong>: IP = 192.168.10.0/27</p>
<ul>
<li>
<p>Subnet Mask: 255.255.255.224</p>
</li>
<li>
<p>Block Size: 32</p>
</li>
<li>
<p>Ranges:</p>
<ul>
<li>
<p>192.168.10.0 – 192.168.10.31</p>
</li>
<li>
<p>192.168.10.32 – 192.168.10.63</p>
</li>
<li>
<p>192.168.10.64 – 192.168.10.95</p>
</li>
<li>
<p>and so on.</p>
</li>
</ul>
</li>
</ul>
<p>Each range gives you <strong>30 usable hosts</strong>.</p>
<hr>
<p>Would you also like me to make a <strong>one-page visual chart</strong> (like a clean graphic) you can download too? 🎯<br>
It would be even easier to print and stick on your wall or binder!</p></body></html><!--EndFragment-->
</body>
</html>
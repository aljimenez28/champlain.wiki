<html>
<body>
<!--StartFragment--><h2 data-start="262" data-end="274">Objective</h2>
<p data-start="275" data-end="549">The original DHCP server failed. The task was to deploy a new DHCP server on <strong data-start="352" data-end="374">FS01 (Server Core)</strong> and configure it so DHCP can be managed remotely from <strong data-start="429" data-end="457">AD02 (Domain Controller)</strong>. The workstation <strong data-start="475" data-end="492">wksAssessment</strong> must receive a DHCP lease from FS01 as proof of success.</p>
<hr data-start="551" data-end="554">
<h2 data-start="556" data-end="579">Environment Overview</h2>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
System | OS Type | Role
-- | -- | --
FS01 | Windows Server Core | DHCP Server (target)
AD02 | Windows Server with GUI | Management and Domain Controller
wksAssessment | Windows 10 workstation | DHCP client to verify success

</div></div>
<hr data-start="837" data-end="840">
<h2 data-start="842" data-end="888">1: Prepare FS01 for DHCP Installation</h2>
<ol data-start="890" data-end="1260">
<li data-start="890" data-end="934">
<p data-start="893" data-end="934">Logged into FS01. Server Core has no GUI.</p>
</li>
<li data-start="935" data-end="996">
<p data-start="938" data-end="996">Launched the Server Configuration utility using <code data-start="986" data-end="995">sconfig</code>.</p>
</li>
<li data-start="997" data-end="1212">
<p data-start="1000" data-end="1082">Set a temporary static IP address (DHCP was down, so FS01 needed a fixed address):</p>
<ul data-start="1086" data-end="1212">
<li data-start="1086" data-end="1110">
<p data-start="1088" data-end="1110">IP address: <code data-start="1100" data-end="1110">10.0.5.8</code></p>
</li>
<li data-start="1114" data-end="1144">
<p data-start="1116" data-end="1144">Subnet mask: <code data-start="1129" data-end="1144">255.255.255.0</code></p>
</li>
<li data-start="1148" data-end="1177">
<p data-start="1150" data-end="1177">Default gateway: <code data-start="1167" data-end="1177">10.0.5.2</code></p>
</li>
<li data-start="1181" data-end="1212">
<p data-start="1183" data-end="1212">DNS server: <code data-start="1195" data-end="1205">10.0.5.6</code> (AD02)</p>
</li>
</ul>
</li>
<li data-start="1213" data-end="1260">
<p data-start="1216" data-end="1260">Tested network connectivity by pinging AD02.</p>
</li>
</ol>
<p data-start="1262" data-end="1342"><strong data-start="1262" data-end="1273">Reason:</strong> FS01 must communicate with the domain before DHCP can be authorized.</p>
<hr data-start="1344" data-end="1347">
<h2 data-start="1349" data-end="1409">2: Install and Authorize DHCP on FS01 (Server Core)</h2>
<ol data-start="1411" data-end="1605">
<li data-start="1411" data-end="1449">
<p data-start="1414" data-end="1449">Opened PowerShell directly on FS01.</p>
</li>
<li data-start="1450" data-end="1495">
<p data-start="1453" data-end="1495">Installed DHCP role with management tools.</p>
</li>
<li data-start="1496" data-end="1563">
<p data-start="1499" data-end="1563">Authorized FS01 in Active Directory so it can issue DHCP leases.</p>
</li>
<li data-start="1564" data-end="1605">
<p data-start="1567" data-end="1605">Verified authorization was successful.</p>
</li>
</ol>
<p data-start="1607" data-end="1705"><strong data-start="1607" data-end="1623">Key concept:</strong><br data-start="1623" data-end="1626">
A DHCP server in a domain cannot hand out leases unless it is authorized in AD.</p>
<hr data-start="1707" data-end="1710">
<h2 data-start="1712" data-end="1749">3: Create DHCP Scope on FS01</h2>
<ol data-start="1751" data-end="2051">
<li data-start="1751" data-end="1903">
<p data-start="1754" data-end="1821">Created a scope called <strong data-start="1777" data-end="1795">"10.0.5.0 LAN"</strong> with the following range:</p>
<ul data-start="1825" data-end="1903">
<li data-start="1825" data-end="1846">
<p data-start="1827" data-end="1846">Start: <code data-start="1834" data-end="1846">10.0.5.100</code></p>
</li>
<li data-start="1850" data-end="1869">
<p data-start="1852" data-end="1869">End: <code data-start="1857" data-end="1869">10.0.5.200</code></p>
</li>
<li data-start="1873" data-end="1903">
<p data-start="1875" data-end="1903">Subnet mask: <code data-start="1888" data-end="1903">255.255.255.0</code></p>
</li>
</ul>
</li>
<li data-start="1904" data-end="2027">
<p data-start="1907" data-end="1931">Configured DHCP options:</p>
<ul data-start="1935" data-end="2027">
<li data-start="1935" data-end="1964">
<p data-start="1937" data-end="1964">Default gateway: <code data-start="1954" data-end="1964">10.0.5.2</code></p>
</li>
<li data-start="1968" data-end="1992">
<p data-start="1970" data-end="1992">DNS server: <code data-start="1982" data-end="1992">10.0.5.6</code></p>
</li>
<li data-start="1996" data-end="2027">
<p data-start="1998" data-end="2027">DNS suffix: <code data-start="2010" data-end="2027">alejandra.local</code></p>
</li>
</ul>
</li>
<li data-start="2028" data-end="2051">
<p data-start="2031" data-end="2051">Activated the scope.</p>
</li>
</ol>
<p data-start="2053" data-end="2116"><strong data-start="2053" data-end="2064">Result:</strong><br data-start="2064" data-end="2067">
FS01 is now ready to assign addresses to clients.</p>
<hr data-start="2118" data-end="2121">
<h2 data-start="2123" data-end="2172">4: Enable Remote DHCP Management on AD02</h2>
<ol data-start="2174" data-end="2441">
<li data-start="2174" data-end="2221">
<p data-start="2177" data-end="2221">Logged into AD02, opened <strong data-start="2202" data-end="2220">Server Manager</strong>.</p>
</li>
<li data-start="2222" data-end="2302">
<p data-start="2225" data-end="2302">Installed <strong data-start="2235" data-end="2256">DHCP Server Tools</strong> (part of Remote Server Administration Tools).</p>
</li>
<li data-start="2303" data-end="2350">
<p data-start="2306" data-end="2350">Opened <strong data-start="2313" data-end="2329">DHCP Console</strong> from the Tools menu.</p>
</li>
<li data-start="2351" data-end="2441">
<p data-start="2354" data-end="2386">Added FS01 to the console using:</p>
<ul data-start="2390" data-end="2441">
<li data-start="2390" data-end="2441">
<p data-start="2392" data-end="2441">Action &gt; Add Server &gt; This authorized DHCP server</p>
</li>
</ul>
</li>
</ol>
<p data-start="2443" data-end="2518"><strong data-start="2443" data-end="2454">Result:</strong><br data-start="2454" data-end="2457">
AD02 can now configure and manage DHCP on FS01 through a GUI.</p>
<hr data-start="2520" data-end="2523">
<h2 data-start="2525" data-end="2578">5: Verify DHCP Functionality (wksAssessment)</h2>
<ol data-start="2580" data-end="3036">
<li data-start="2580" data-end="2632">
<p data-start="2583" data-end="2632">Opened network adapter settings on wksAssessment.</p>
</li>
<li data-start="2633" data-end="2737">
<p data-start="2636" data-end="2663">Ensured the NIC was set to:</p>
<ul data-start="2667" data-end="2737">
<li data-start="2667" data-end="2700">
<p data-start="2669" data-end="2700">Obtain IP address automatically</p>
</li>
<li data-start="2704" data-end="2737">
<p data-start="2706" data-end="2737">Obtain DNS server automatically</p>
</li>
</ul>
</li>
<li data-start="2738" data-end="2773">
<p data-start="2741" data-end="2773">Released and renewed IP address.</p>
</li>
<li data-start="2774" data-end="2926">
<p data-start="2777" data-end="2800">Verified the new lease:</p>
<ul data-start="2804" data-end="2926">
<li data-start="2804" data-end="2851">
<p data-start="2806" data-end="2851">IP address was within <code data-start="2828" data-end="2851">10.0.5.100-10.0.5.200</code></p>
</li>
<li data-start="2855" data-end="2889">
<p data-start="2857" data-end="2889">DHCP server listed as <code data-start="2879" data-end="2889">10.0.5.8</code></p>
</li>
<li data-start="2893" data-end="2926">
<p data-start="2895" data-end="2926">DNS server listed as <code data-start="2916" data-end="2926">10.0.5.6</code></p>
</li>
</ul>
</li>
<li data-start="2928" data-end="3036">
<p data-start="2931" data-end="2995">Returned to AD02 and verified that wksAssessment appeared under:</p>
<ul data-start="2999" data-end="3036">
<li data-start="2999" data-end="3036">
<p data-start="3001" data-end="3036">DHCP &gt; FS01 &gt; IPv4 &gt; Address Leases</p></li></ul></li></ol><!--EndFragment-->
</body>
</html>
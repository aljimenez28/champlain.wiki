# Overview

This lab focused on hardening a web server by mitigating common information disclosure and HTTP method vulnerabilities. While the original lab was designed for Apache on Linux, this implementation was completed using **Microsoft IIS 10.0 on Windows Server**.

Equivalent IIS configurations were applied to achieve the same security outcomes.

---

# Environment

- Web Server: Microsoft IIS 10.0
- OS: Windows Server
- Web Root: `C:\inetpub\SEC260Site`
- Web Server IP: `10.0.17.91`
- Testing Tools:
  - Google Chrome (Developer Tools)
  - Telnet (for HTTP method testing)

---

# Part I – Remove Server Version Banner

## Objective
Prevent exposure of server version information in HTTP response headers.

---

## Initial State

Using Chrome Developer Tools (F12 → Network → Headers), the following was observed:

```text
Server: Microsoft-IIS/10.0
```

This reveals both:

- Web server type (IIS)
- Exact version (10.0)

This information aids attackers during reconnaissance.
<img width="900" height="550" alt="image" src="https://github.com/user-attachments/assets/369491f3-2457-4d22-9392-23fe3534ab01" />

## Implementation

Used IIS Configuration Editor to remove the server header.

Steps:

1. Open IIS Manager
2. Select server (top level)
3. Open Configuration Editor
4. Navigate to:
   - `system.webServer/security/requestFiltering`
5. Set:
   - `removeServerHeader = True`
6. Apply changes
7. Restart IIS:

```
iisreset
```

## Verification

Rechecked response headers in Chrome:

- Server header was no longer present
<img width="776" height="453" alt="image" src="https://github.com/user-attachments/assets/e075257e-0ff1-403e-bc64-8d0cbab9c1f5" />

Screenshot captured for deliverable

## Issue Encountered

Initially attempted to use URL Rewrite Module to remove the header.

Problem:

- Header was not removed
- Additional headers appeared instead

Solution:

- Switched to built-in IIS feature:
  - `removeServerHeader = True`
  - This successfully removed the header

# Part II – Disable Directory Browsing

## Objective

Prevent users from viewing directory contents through the browser.

##  Initial Setup

Created test directory and files:

```
C:\inetpub\wwwroot\test\
    ├── hi.txt
    └── hello.txt
```

##  Issue Encountered

Problem:

Accessing:

```
http://10.0.17.91/test
```

Returned:

```
404 - File or directory not found
```

Root Cause:

- IIS site was not using wwwroot
- Actual physical path: `C:\inetpub\SEC260Site`
- Test folder was created in wrong location

Solution:

- Moved test folder into: `C:\inetpub\SEC260Site`

##  Vulnerable State (Before)

Enabled directory browsing:

Steps:

1. IIS Manager
2. Select site
3. Open Directory Browsing
4. Click Enable

Accessed:

```
http://10.0.17.91/test/
```

Result:

- File listing displayed

<img width="539" height="357" alt="image" src="https://github.com/user-attachments/assets/753a2901-773f-4441-8f5e-5d0fb2b10456" />

Screenshot captured

##  Hardening

Disabled directory browsing:

Steps:

1. IIS Manager
2. Select site
3. Open Directory Browsing
4. Click Disable

##  Verification

Accessed:

```
http://10.0.17.91/test/
```

Result:

```
403 Forbidden
```

##  Additional Verification

Direct file access still worked:

```
http://10.0.17.91/test/hi.txt
http://10.0.17.91/test/hello.txt
```

 Screenshots captured

#  Part III – Disable TRACE Method

##  Objective

Prevent Cross-Site Tracing (XST) attacks by disabling the TRACE HTTP method.

##  Testing TRACE (Initial)

Used telnet:

```
telnet localhost 80
TRACE / HTTP/1.1
Host: test
```

##  Unexpected Result

Received:

```
HTTP/1.1 501 Not Implemented
```

##  Investigation

Attempted Fix:

Added registry key:

```
HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\InetInfo\Parameters
```

Created:

```
EnableTraceMethod = 1
```

Restarted IIS:

```
iisreset
```

## Issue Encountered

TRACE still returned:

```
501 Not Implemented
```

Root Cause:

- IIS (or system configuration) does not support TRACE
- TRACE disabled at server implementation level
- Not controlled by Request Filtering or registry alone

## Hardening (Explicit)

Even though TRACE was already disabled, added explicit deny rule:

Steps:

1. IIS Manager
2. Open Request Filtering
3. Go to HTTP Verbs
4. Add:
   - Deny Verb: `TRACE`
5. Restart IIS:

```
iisreset
```

##  Final Verification

Retested TRACE:

```
telnet localhost 80
TRACE / HTTP/1.1
Host: test
```

Result:

```
HTTP/1.1 501 Not Implemented
```

## Explanation

- TRACE is not supported by IIS in this configuration
- This effectively prevents TRACE-based attacks
- The server is already hardened by default
- Additional deny rule reinforces security policy

Screenshot captured

# Conclusion

This lab successfully demonstrated web server hardening techniques using IIS equivalents of Apache configurations:

## Completed Security Controls

- Removed server version disclosure
- Disabled directory browsing
- Verified TRACE method is not supported

##  Key Takeaways

- IIS and Apache use different mechanisms for security controls
- Proper configuration paths (physical directories) are critical
- Some modern systems disable insecure methods by default
- Understanding why something is secure is as important as implementing it

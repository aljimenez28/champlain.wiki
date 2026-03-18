## Overview

In this lab, I installed Internet Information Services on a Windows client, verified the IIS installation, created a new website, configured anonymous authentication, set a custom default document, tested the website in a browser, and reviewed the IIS log files. This journal documents the exact steps completed, the issues encountered, and the solutions used to resolve them.

---

## Objectives

1. Install IIS on a Windows client
2. Verify the default IIS site loads in a browser
3. Create a custom website in IIS
4. Configure anonymous authentication
5. Create and use a custom HTML default page
6. Verify browser access and log generation
7. Answer the lab questions

---

## Commands and Paths Used

### Browser tests

```text
http://localhost
http://<IP_Address>
```

### Important file system paths

```text
C:\inetpub
C:\inetpub\wwwroot
C:\inetpub\SEC260Site
C:\inetpub\logs\LogFiles
```

### Windows tools opened

```text
Control Panel
IIS Manager
Notepad
services.msc
```

---

## Step by Step Procedure

## Part 1. Install IIS on Windows Client

### Step 1

Opened the Windows search bar and typed:

```text
Control Panel
```

Then opened **Control Panel**.

### Step 2

Confirmed **View by** was set to **Category**.

### Step 3

Clicked:

```text
Programs
```

### Step 4

Clicked:

```text
Turn Windows features on or off
```

### Step 5

In the **Windows Features** window, expanded:

```text
Internet Information Services
```

### Step 6

Confirmed this option was enabled:

```text
Web Management Tools
IIS Management Console
```

### Step 7

Enabled the actual web server component by checking:

```text
World Wide Web Services
```

This was the critical missing part during troubleshooting.

### Step 8

Clicked **OK** and waited for Windows to install the required IIS features.

### Step 9

Opened Windows search and typed:

```text
IIS
```

Then launched **Internet Information Services Manager**.

### Step 10

Tested IIS in a browser using:

```text
http://localhost
```

and then:

```text
http://<IP_Address>
```

Once IIS was fully installed, the default IIS welcome page loaded successfully.

---

## Part 2. Add a Website to IIS

### Step 1

Opened **IIS Manager**.

### Step 2

In the **Connections** pane, expanded the system name and right clicked **Sites**.

### Step 3

Selected:

```text
Add Website
```

### Step 4

Entered a site name:

```text
SEC260Site
```

### Step 5

For **Physical Path**, browsed to:

```text
C:\inetpub
```

Then created a new folder named:

```text
SEC260Site
```

Final path used:

```text
C:\inetpub\SEC260Site
```

### Step 6

Accepted the default binding on port 80.

### Step 7

Checked:

```text
Start Website Immediately
```

### Step 8

Accepted the duplicate binding warning. This warning was expected because both the default site and the new site were configured to use port 80.

### Step 9

Selected **Default Web Site** and stopped it.

### Step 10

Selected **SEC260Site** and started it.

---

## Part 3. Configure Anonymous Authentication

### Step 1

In **IIS Manager**, selected the custom website.

### Step 2

Double clicked:

```text
Authentication
```

### Step 3

Selected:

```text
Anonymous Authentication
```

### Step 4

Clicked:

```text
Edit
```

### Step 5

Selected:

```text
Application pool identity
```

### Step 6

Clicked **OK**.

This allowed anonymous visitors to access the website using the default IIS identity configuration.

---

## Part 4. Set the Default Document

### Step 1

Opened **Notepad**.

### Step 2

Created a test page with the following content:

```html
SEC 260 Test Page for Andrei
```

### Step 3

Saved the file as:

```text
sec260.html
```

Important settings used while saving:

1. File name: `sec260.html`
2. Save as type: `All Files`

### Step 4

Because the system would not allow saving directly into `C:\inetpub\SEC260Site`, the file was first saved in **Documents**.

### Step 5

Copied the file from **Documents** into:

```text
C:\inetpub\SEC260Site
```

### Step 6

Returned to **IIS Manager** and selected the custom site.

### Step 7

Double clicked:

```text
Default Document
```

### Step 8

Clicked **Add** and entered:

```text
sec260.html
```

### Step 9

Moved `sec260.html` to the top of the default document list.

### Step 10

Clicked the website and selected **Restart**.

### Step 11

Opened the browser and tested the page using:

```text
http://localhost
```

The browser displayed the custom page text successfully.

---

## Deliverables Completed

### Deliverable 1

Screenshot of **IIS Manager** showing the custom website created.

### Deliverable 2

Screenshot of the custom page displayed in the browser.

### Deliverable 3

Screenshot of the IIS web server log contents after visiting the website.

To locate the logs, navigated to:

```text
C:\inetpub\logs\LogFiles
```

Then opened the appropriate log folder and viewed the latest log file.

---

## Problems Faced and Solutions

## Problem 1. Browser would not load the IIS page

### Issue

At the verification stage, the browser would not load the site using the Windows host IP address.

### Cause

IIS Manager was installed, but the full web server features were not installed. Only the management tools were enabled.

### Solution

Returned to **Windows Features** and enabled:

```text
Internet Information Services
World Wide Web Services
```

After installing the missing features, IIS functioned correctly.

---

## Problem 2. No Start option for Default Web Site

### Issue

Inside IIS Manager, the **Start** option for the default site was missing.

### Cause

The system lacked the actual web server components, so the site could not run.

### Solution

Enabled **World Wide Web Services** in the Windows Features menu. After installation, the site controls appeared and the web service worked as expected.

---

## Problem 3. World Wide Web Publishing Service was missing

### Issue

While checking `services.msc`, the **World Wide Web Publishing Service** was not listed.

### Cause

Again, IIS had only been partially installed.

### Solution

Installed the missing IIS web server components by enabling **World Wide Web Services**.

---

## Problem 4. `C:\inetpub` folder did not exist

### Issue

When trying to browse for the site folder, `C:\inetpub` was missing.

### Cause

This folder is created when IIS installs correctly. Since the web server features were missing, the folder had not been created.

### Solution

Completed the IIS installation properly by enabling the missing components. After that, `C:\inetpub` appeared automatically.

---

## Problem 5. Permission denied when saving `sec260.html`

### Issue

Notepad displayed a permissions error when trying to save directly into:

```text
C:\inetpub\SEC260Site
```

### Cause

The protected IIS folder required elevated privileges.

### Solution

Saved the file in **Documents** first, then copied it into the IIS site folder and approved the permission prompt.

---

## Problem 6. Unclear instruction about IIS Management Console

### Issue

The lab directions said to “confirm Web Management Tools and IIS Management Console,” which could be interpreted as manually selecting more options.

### Cause

The wording in the lab was vague.

### Solution

Confirmed that **IIS Management Console** was checked, but did not enable unnecessary management options. The important fix was enabling **World Wide Web Services**.

---

## Lab Questions

### 1. What is the default user account that runs IIS?

```text
IUSR
```

### 2. Where is the path of the default location for websites with IIS?

```text
C:\inetpub\wwwroot
```

### 3. What is the default path for web server logs?

```text
C:\inetpub\logs\LogFiles
```

---

## Conclusion

This lab successfully demonstrated how to install and configure IIS on a Windows client. I installed the correct IIS components, verified the default site, created a custom site in `C:\inetpub\SEC260Site`, configured anonymous authentication, created a custom HTML page, set it as the default document, tested the website in a browser, and reviewed the IIS logs. The main challenge was that only the IIS management tools were initially installed, which prevented the website from functioning until the missing **World Wide Web Services** feature was added.
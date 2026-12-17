# Project 9: Automated Identity Lifecycle Management (JML) in Microsoft Entra (ON HOLD)

If you've made it this far into this project, you know that we're going to the use the same 5 users and groups. It hasn't changed at all, but this time we're going to use PowerShell for this project. If PowerShell doesn't work for you, then it is fitting to use the Azure Cloud Shell by accessing their portal and logging into your administrator account. 

In this project, we'll be testing JML through these 3 scenarios:

(Joiner): Your Finance employee's access will be removed temporarily, but with the automation, it should be restored again.

(Mover): Your IT employee will be temporarily staged as a Sales employee, but the automation will transfer him back to IT.

(Leaver): The contractor that you've disabled will be checked, and the automation should ensure that it has no managed access group access.

# Task 1: Prepare Your Environment

First, you'll access your [Microsoft Azure Portal](https://www.portal.azure.com) and log into your administrator account if you don't have PowerShell. Click Cloud Shell on the top right of the portal. If you have PowerShell, then open up the application on your operating system through Command Prompt, Terminal, etc. 

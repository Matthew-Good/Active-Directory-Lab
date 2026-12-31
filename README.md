# Active Directory Lab

I built an Active Directory lab in VirtualBox using Windows Server 2022 Standard Evaluation and a Windows 11 client.

The domain controller is AZ-DC-1 at 10.1.10.2. The client is Desktop1 at 10.1.10.3. Both belong to the mattsroot.com domain.

I installed Active Directory and DNS, created the domain, joined the Windows client, and tested signing in with a domain account.

The Windows client initially had a black screen. Changing its virtual CPU count from two to three allowed the installer to start.

Screenshots are in the 01-setup folder.

Next, I will practice creating departmental users and groups, setting folder permissions, and applying Group Policy.

Initial setup followed Parts 1–4 of Kevtech IT Support’s Helpdesk Lab 2025 series.

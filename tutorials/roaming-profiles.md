# Roaming profiles with a hidden home$ share
Category: Windows Server
Summary: Preparing the file share that stores user profiles on Windows Server.

## Goal
Set up the shared folder that roaming profiles need, so a user's settings follow them to any computer on the domain.

## Steps
1. Create a folder named `HOME$`. The dollar sign hides the share.
2. Open Properties, then Sharing, then **Advanced Sharing**, and tick **Share this folder**.
3. Click **Permissions**, remove Everyone, and add **Authenticated Users** with Modify.
4. On the Security tab, click **Advanced**, disable inheritance and remove the Users entries.
5. Keep System, Administrators and Creator Owner with Full control.

## Test
Map a network drive on the Windows 10 client to the share.

## Full notes with screenshots
[Open the PDF](itinerant_profiles__1_.pdf)

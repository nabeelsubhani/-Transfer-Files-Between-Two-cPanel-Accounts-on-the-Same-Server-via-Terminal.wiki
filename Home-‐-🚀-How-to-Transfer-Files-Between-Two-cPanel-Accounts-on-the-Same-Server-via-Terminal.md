
# 🚀 How to Transfer Files Between Two cPanel Accounts on the Same Server via Terminal
If you manage multiple cPanel accounts on a shared server and need to transfer files between them, you don’t need to download and re-upload everything manually. You can do it in seconds directly through the terminal — if you have root access via WHM.

In this guide, we’ll show you how to quickly move a file (or folder) from one cPanel account to another on the same server using the cp command.

## 🔐 Accessing Terminal via WHM
To use terminal commands between cPanel users, you must have WHM (Web Host Manager) access with root privileges. Here's how to access the terminal:

1. Log in to your **WHM panel** (https://yourserverip:2087).
2. Search for **“Terminal”** in the left sidebar.
3. Click on **Terminal.**
4. You now have root access to the server’s command line.

## 📁 Example: Transferring a File Between cPanel Accounts
Let’s say we want to copy a zip file from user user1 to user user2.

Here’s the command:

`cp -r /home/user1/public_html/file.zip /home/user2/public_html/`

### 📌 Breakdown:

`cp -r: Copies the file or directory recursively (for folders).`

`/home/user1/public_html/file.zip:` The source file path belonging to user works.

`/home/user2/public_html/:` The destination path under user user2.

After running the command, the file file.zip will appear in user2 public_html directory.

### ⚠️ Important Notes
Make sure the destination directory has the correct ownership and permissions. You can adjust it using:

`chown user2:user2 /home/user2/public_html/file.zip`

This method only works if both users are on the same server.

Root access is mandatory — regular cPanel users can't perform cross-account file operations.

Transferring files between cPanel accounts on the same server is simple and efficient with terminal access via WHM. Use this technique to save time, especially during migrations or staging updates.

Have questions or need more automation tips for cPanel/WHM? Drop a comment or star the repo!

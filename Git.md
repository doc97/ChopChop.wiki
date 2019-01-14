The purpose of this document is to introduce [Git](https://git-scm.com/) in a
friendly and simple manner. While there are many other tutorials out there,
such as Git's own [tutorial](https://git-scm.com/book/en/v2) which I highly
recommend, I will try to give you the necessary tools to work with so that
you can comfortably use Git in your day-to-day tasks.

## Step 1: Installing Git

**Windows**

Visit https://git-scm.com and press the 'Download x.xx.x for Windows', where
x.xx.x is the current version number.

Save the .exe file, and execute it. Follow the on-screen instructions.

Leave the default components as they are, select a text editor you are
comfortable with. Note that Vim might be a bit challenging if you've never used
it before. Nano is another command line editor, which is easier to use for
beginners.

Keep the default settings until the end and press 'Install'. Finally, to start
using Git, search for 'Git Bash' in the Windows Search and run it. It will
open a terminal window similar to those found on Linux. You will enter all
git commands here.

**Linux**

Git can be found from your package manager.

_Debian_
```bash
sudo apt install git
```

_Fedora/RHEL/CentOS_
```bash
sudo dnf install git
```

## Step 2: Setting up SSH keys
> All of the following commands are entered into either a terminal if you're on
> Linux, or Git Bash if you're using Windows.

To avoid having to enter your credentials every time you interact with the Github
repository, we are going to set up SSH keys. So instead of authenticating with
your usual username and password, you can use the SSH key. Furthermore, once your
SSH has used once, it can be used again without requiring you to enter a password
again (yes, SSH keys are protected by a password of their own).

### 2.1 Generating your SSH key
```bash
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
```
This will create a new 4096-bit RSA SSH key. When prompted for the file
location, press Enter to keep the default value. When prompted for a
passphrase, type a secure password.

**Note:** Do not forget this password as you will have to create a new SSH key
if you do.

```bash
git clone 
```

### 2.2 Adding your SSH key to the ssh-agent
To avoid having to re-enter the SSH key password every time, we're going to
add the SSH key to a program called `ssh-agent`.

```bash
eval $(ssh-agent -s)
ssh-add ~/.ssh/id_rsa
```

The first command starts the `ssh-agent` in the background and the second adds
the SSH key we generated in the previous section. `~` is a shortcut for your
"home" folder, on Windows it's your user directory `/c/Users/you`.

### 2.3 Adding the SSH key to your Github account
One last thing, open the SSH key in a text editor and copy the contents to the
clipboard. If you're following this guide it can be found at `~/.ssh/id_rsa`
on Linux and at `C:\Users\you\.ssh\id_rsa` on Windows.

Next, navigate to [Github settings](https://github.com/settings/profile) and
click the `SSH and GPG keys` section on the left. Once there, click the green
button `New SSH key` and paste the SSH key you copied into the "Key" box. You
should give the key an informative title such as "Windows HP Laptop".

After that just press `Add SSH key` and you are all set up.

## Step 3: Cloning a repository
```bash
git clone git@github.com:<username>/<repository>.git
```

So for example to clone our repository:
```bash
git clone git@github.com:doc97/ChopChopChop.git
```

Easy! Now all you need to do is to change directory into the repository.
```bash
cd ChopChopChop
```
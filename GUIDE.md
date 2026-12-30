# How to put your own name on this app

This app is a private AI chat website. Follow these steps to make it show **your** name and photo.

## Before you start
You need a Linux computer or server with **Git** and **Docker** installed.
Check with these two commands. Each should print a version number:

```bash
git --version
docker --version
```

## Step 1: Download the code

```bash
git clone https://github.com/umaraza/ask-umar-llm.git
cd ask-umar-llm
```

## Step 2: Add your photo
Copy your photo into the app and name it `me.jpg`:

```bash
cp /path/to/your-photo.jpg web/public/me.jpg
```

Replace `/path/to/your-photo.jpg` with where your photo really is.

## Step 3: Put your name in
Change the four values below to your own details, then paste all of it into the terminal and press Enter:

```bash
NAME="Your Full Name"
SHORT="YourName"
ROLE="Your Job Title"
LINK="https://www.linkedin.com/in/your-profile"

sed -i \
  -e "s/Ask Umar/Ask $SHORT/g" \
  -e "s/Muhammad Umar Raza/$NAME/g" \
  -e "s/DevOps Engineer/$ROLE/g" \
  -e "s#https://www.linkedin.com/in/muhammad-umar-raza-devops#$LINK#g" \
  web/public/index.html backend/server.py
```

What this does: it finds the old name, job and link in two files and swaps in yours.

## Step 4: Start the app

```bash
docker compose up -d --build
```

The first start can take several minutes because it downloads the AI model.

## Step 5: Open it
In your browser go to:

```
http://YOUR-SERVER-IP:3001
```

Click **Create account**, sign up with any email and a password of 8+ characters, and start chatting.
Click your round photo at the top right to see your name and LinkedIn.

## Common problems
- **The old photo or name still shows:** press Ctrl+F5 in the browser.
- **The AI does not answer:** wait a few minutes. The model is still downloading.
  Check with `docker compose logs model`.
- **Changed something and want to restart:** run `docker compose up -d --build` again.
- **Stop the app:** `docker compose down`

## Want to share your changes?
Create a branch, push it, and open a pull request on GitHub.

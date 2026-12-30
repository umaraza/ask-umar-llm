# Customize this app with your own name

1. Fork this repo, then clone your fork.
2. Replace `web/public/me.jpg` with your photo (keep the name `me.jpg`).
3. Run this in the repo folder, with your own details:

   ```bash
   NAME="Your Full Name"; SHORT="YourName"; ROLE="Your Job Title"
   LINK="https://www.linkedin.com/in/your-profile"

   sed -i \
     -e "s/Ask Umar/Ask $SHORT/g" \
     -e "s/Muhammad Umar Raza/$NAME/g" \
     -e "s/DevOps Engineer/$ROLE/g" \
     -e "s#https://www.linkedin.com/in/muhammad-umar-raza-devops#$LINK#g" \
     web/public/index.html backend/server.py
   ```

4. Optional: edit `SYSTEM_PROMPT` in `backend/server.py` to change how the AI behaves.
5. Start it: `docker compose up -d --build`
6. Open `http://SERVER-IP:3001`.

## Contributing

Make a branch, push it, and open a pull request.

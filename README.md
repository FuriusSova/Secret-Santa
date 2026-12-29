# Secret Santa

A browser game for a group sharing one device. Each person registers a wish list, then the group draws names and takes turns checking who they are buying for.

## Start a game

With Node.js and npm installed, run `npm ci` and `npm start` in the project root. Wait for `Ready` and visit [localhost:3000](http://localhost:3000). Set `PORT` to change the listening port.

1. Enter a first and last name and up to ten wishes, one per line. Click **Register**.
2. When the form clears, repeat for each player. Register at least three people.
3. Click **Create pairs** once everyone has registered.
4. Pass the device around. Each person selects their own name privately to see their recipient and wish list.

**Restart game clears the group.** Starting the server also recreates the database tables. Finish the draw before stopping or restarting the process.

## How it works

The [browser client](client/index.js) creates the pairings. [Express](app.js) serves the client and stores player and pairing records through Sequelize and SQLite.

| Method | Route | Action |
| --- | --- | --- |
| POST | `/api/adduser` | Register a player |
| GET | `/api/getuser` | List players |
| POST | `/api/setpairs` | Store a pairing |
| POST | `/api/getreceiver` | Look up a recipient |
| GET | `/api/restart` | Reset the game |

Anyone with access can select another player's name. Use this with a trusted group and keep the server private.

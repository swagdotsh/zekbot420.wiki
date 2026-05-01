# Getting Started
Regular user? Server admin? Unless you're a developer, this page isn't for you. 

Before running the bot, make sure you have:

- [**Node.js**](https://nodejs.org/en) (LTS recommended)
- **npm** (comes with Node.js anyway)
- A **Discord bot token** (from the Discord Developer Portal)
- Any required API keys (if you enable integrations like *last.fm*)
- A PostgresSQL-supported database (I recommend [Neon](https://neon.com/))

## Clone the repository and install dependencies
Open your terminal and run:

```
git clone https://github.com/himynameisdon/zekbot420.git
```
Next, navigate to that folder with `cd`:
```
cd zekbot420
```
Next, install node.js if you haven't already. If you have, run:
```
npm install
```
This reads the `package.json` file in root and downloads all the necessary packages for zekbot420 to function.
## Configuration
First, head over to the [Discord Developer Portal](https://discord.com/developers/applications) and create a new application. Name your application, copy your Application ID, then head over to **Bot** (under **Overview**) and get your bot token. **Make sure to keep it safe and copy it**, you won't be able to see it again unless you reset it.

Next, add it to your bot configuration files (see [Creating the `.env` file](https://github.com/justadonisstar/zekbot420/wiki/Configuration#creating-the-env-file)). 

---

zekbot420 is now set up. For further configuration, [see the Configuration page](https://github.com/justadonisstar/zekbot420/wiki/Configuration).
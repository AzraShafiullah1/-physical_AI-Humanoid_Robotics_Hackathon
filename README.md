# Website

This website is built using [Docusaurus](https://docusaurus.io/), a modern static website generator.

## Installation

```bash
yarn
```

## Local Development

```bash
yarn start
```

This command starts a local development server and opens up a browser window. Most changes are reflected live without having to restart the server.

## Build

```bash
yarn build
```

This command generates static content into the `build` directory and can be served using any static contents hosting service.

## Deployment

Using SSH:

```bash
USE_SSH=true yarn deploy
```

Not using SSH:

```bash
GIT_USER=<Your GitHub username> yarn deploy
```

If you are using GitHub pages for hosting, this command is a convenient way to build the website and push to the `gh-pages` branch.


step 1
# How to Use Claude Code with Qwen Models for Free

## ⭐ Requirements  
Before beginning, make sure the following are installed:

- **Qwen CLI** (installed and authenticated)  
- **Node.js v18 or later**

---

## 🧩 Qwen CLI Installation  
Install the latest Qwen Code CLI:

```bash
npm install -g @qwen-code/qwen-code@latest
```

Verify the installation:

```bash
qwen --version
```

---

## 🚀 Step 1: Install Claude Code Router  
Install Claude Code and the router globally:

```bash
npm install -g @anthropic-ai/claude-code @musistudio/claude-code-router
```

---

## 🔑 Step 2: Get Your Qwen Access Token  

```
C:\Users\PC_USER\.qwen\oauth_creds.json
```
You will see something like this:

```json
{
  "access_token": "YOUR_QWEN_ACCESS_TOKEN_HERE",
  "token_type": "Bearer",
  "refresh_token": "YOUR_QWEN_REFRESH_TOKEN_HERE",
  "resource_url": "portal.qwen.ai",
  "expiry_date": 1764876220290
}
```

Copy your **access_token** — you’ll add it to the router config.

---

## 📁 Step 3: Create Required Folders  
Run inside your WSL terminal:

```bash
mkdir -p ~/.claude-code-router ~/.claude
```

---

## ⚙️ Step 4: Create the Router Configuration  
Paste this to generate the config file:

```bash
cat > ~/.claude-code-router/config.json << 'EOF'

{  
  "LOG": true,  
  "LOG_LEVEL": "info",  
  "HOST": "127.0.0.1",  
  "PORT": 3456,  
  "API_TIMEOUT_MS": 600000,  
  "Providers": [  
    {  
      "name": "qwen",  
      "api_base_url": "https://portal.qwen.ai/v1/chat/completions",  
      "api_key": "YOUR_QWEN_ACCESS_TOKEN_HERE",  
      "models": [  
        "qwen3-coder-plus",  
        "qwen3-coder-plus",  
        "qwen3-coder-plus"  
      ]  
    }  
  ],  
  "Router": {  
    "default": "qwen,qwen3-coder-plus",  
    "background": "qwen,qwen3-coder-plus",  
    "think": "qwen,qwen3-coder-plus",  
    "longContext": "qwen,qwen3-coder-plus",  
    "longContextThreshold": 60000,  
    "webSearch": "qwen,qwen3-coder-plus"  
  }  
}

EOF
```

---

## ▶️ Step 5: Start Using Claude Code with Qwen  
Restart the router:

```bash
ccr restart
```

Launch Claude Code with Qwen support:

```bash
ccr code
```

Test:

```
> hi
```

---

## 🔄 Handling 401 Token Errors  
If your Qwen OAuth token expires:

### 1️⃣ Reauthenticate  
If tokens don’t match, delete `oauth_creds.json` and run:

```bash
qwen
```

### 2️⃣ Update your router config  
```powershell
notepad "$env:USERPROFILE\.claude-code-router\config.json"
```

Replace `api_key` with the new `access_token`.

### 3️⃣ Restart the router  
```bash
ccr restart
```

PowerShell users: ensure your shell environment is correctly set.

---
Don't forgot to subscribe Youtube Channel [Subhan Kaladi](https://www.youtube.com/@subhankaladi)




step 2
Prompt use kiye hai is projct mein on Terminal 

/sp.constitution Create a Constitution document for a book about "Pysical AI" with these requirement: 
-Target audience: beginners to intermediate
-Tech stack: Docusaurus for documentation
-Focus on hands-on learnig 
provide the constitution with: Vision, Core Principles, Success Criteria, Constraints, Stakeholders, and Brand Voice.

 /sp.specify 
Based on the Constitution for the Physical AI book, create a complete and detailed Specification with the following requirements:

1. **Book Structure**
   - 1 chapter with 3 lessons
   - Provide titles and descriptions for the chapter and each lesson.

2. **Content Guidelines**
   - Define tone, depth, audience, and examples.
   - Provide a strict lesson format template that every lesson must follow.

3. **Docusaurus-Specific Requirements**
   - Provide the required folder organization for the /docs structure.
   - Provide the required sidebars.js configuration for the lessons.
   - Provide required front-matter for each lesson markdown file.
   - Provide formatting rules (headings, admonitions, images, keywords).
Ensure the final output is complete, structured, and production-ready for immediate use inside a Docusaurus documentation website.


/sp.plan Create a Development Plan for building this book in Docusaurus. Include:
 1. Docusaurus setup steps and configuration 
 2. Content development  phasers
 3. File structure for chapters and lessons
 

/sp.tasks Break down the plan into specific executable tasks as a checklist. Inclde:
1. Decusaurus setup tasks
2. Chapter development tasks (for 1 chapter with 3 lessons)


> /sp.implement in physical-ai-book you have already this folder and update this  ​



# npx create-docusaurus@latest physical-ai-book classic

Termina open 
cd physical-ai-book
npm start"# -physical_AI-Humanoid_Robotics_Hackathon" 
"# -physical_AI-Humanoid_Robotics_Hackathon" 

/init command:

1. /init reads a repo and creates a CLAUDE.md that loads into every sesssion

2. /init studies your code first, then fills CLAUDE.MD with what Claude needs to work in it.

![alt text](image-2.png)

--> Many developes online say: don't run /init
--> "It fills CLAUDE.md with noise":
--> CLAUDE.md: a notes file claude code reads at the start of every session

--> "It wastes tokens":
--> Tokens: the small pieces of text an LLM reads and writes. You pay for each one.

"Their advice skip /init and write CLAUDE.md yourself"
--> Experts can skip /init. Beginners should run it.

--> After /init, read every line and keep it, delete it, or move it.
![alt text](image-3.png)

--> Default /init reads your project then create one claude.md file.

1. You type /init - on tip-spilt, a 13 file Reat app
2. it reads the project - itself, no subagent
3. It creates CLAUDE.md - No questions first
4. Done - one file

Better Version of /init:
--> CLAUDE_CODE_NEW_INIT=1: /init asks you first

1. It asks what to set up
2. It spawns a subagent
3. It asks about your work
4. it shows a plan
5. you approve it, it writes

Turn on the new /init for one session, or for good.

1. One Session
   --> CLAUDE_CODE_NEW_INIT=1 claude
   --> /init

2. Every Session:
   --> .claude/settings.json
   {
   "env":{
   "CLAUDE_CODE_NEW_INIT":"1"
   }
   }

Add it to the env block of your settings file.

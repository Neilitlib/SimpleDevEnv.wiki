* Welcome to the SimpleDevEnv wiki!

* Simple dev environment
* https://nodejs.org/en follow install instructions
* https://git-scm.com/ follow install instructions
* `npm install -g pnpm` in Git CMD
* update if needed
* download the code from github `git clone https://github.com/username/reponame`
* change directory to code folder
* `dir`
* `cd directoryname`
* `corepack up`
 
![image](https://github.com/Neilitlib/SimpleDevEnv/assets/156208958/f890f972-e2c4-4784-b273-26ca0539cbd1)

* `pnpm install`
![image](https://github.com/Neilitlib/SimpleDevEnv/assets/156208958/7715e589-d580-4b1b-ab67-d00429f70ad2)


If this shit happens:
![image](https://github.com/Neilitlib/SimpleDevEnv/assets/156208958/67a8ad8c-68d9-4845-9fab-35e48b320c7f)
Type this instead: `npm install -g pnpm@8.15.8` and update that later... eventually.... possibly never until it breaks.

* `pnpm run dev`


***


* Updating after changes have been made remotely (if fellow dev pushes changes, and i want to see them run this)
* `git pull --rebase`
* `pnpm install`
* `pnpm run dev`


***

* Pushing changes to git
* _**Make sure you are in the c:\users\username\foldername directory**_
* If necessary Ctrl+C to quit `pnpm run dev` env
* `git add .`
* `git commit -m "<description of the changes you made>"`
* `git push`
this may fail if there are changes made by someone else that you have not pulled.
try `git pull --rebase`, then `git push` again
 

*** Install VS Code and point it to the lib/repo


***


* discard local changes `git reset --hard HEAD`
* clean working dir by removing untracked files and directories ` git clean -df`
* run `git pull --rebase`
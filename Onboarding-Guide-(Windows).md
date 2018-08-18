# Lidraughts Development Onboarding (Windows)

These are the dependencies and steps to getting a local lidraughts development environment set up on Windows.

##  Dependencies
 - Git
 - [sbt](http://www.scala-sbt.org/0.13/docs/Installing-sbt-on-Windows.html) If 13.6 then open `bin/sbt.bat` and change `set INIT_SBT_VERSION=_TO_BE_REPLACED` to `set INIT_SBT_VERSION=0.13.16` (around line 50)
 - [MongoDB](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-windows/)
 - `npm` from [Node.js](https://nodejs.org/en/).
 - [nginx](http://nginx.org/en/docs/windows.html)
 - [yarn](https://yarnpkg.com/lang/en/docs/install/)
 - `gulp-cli` (`yarn global add gulp-cli`)
 - Powershell (likely already on your machine) - required version >= 4.0 (in order to have CopyTo method)


## Steps
0. For reliable results, close any nginx.exe processes that may be running from task manager if you used nginx.exe for some other task or previous attempt to set up lidraughts. Optionally, delete any mongod.lock files if you used MongoDB for any previous task or attempt to set up lidraughts.
1. Start cmd.exe (Command Prompt)
2. Navigate to the parent directory that the lidraughts project will be downloaded into, for example: `cd C:\` Note: if you use another path besides C:\, be sure to modify the path as required in the steps below.
3. Then `git config --global core.autocrlf false`
4. Then `git clone --recursive https://github.com/RoepStoep/lidraughts.git`
5. Then `git config --global core.autocrlf true`
6. Navigate into the project root folder by doing `cd lidraughts`
7. Download and copy the `geoip.ps1` file from https://github.com/ornicar/lila/tree/master/bin/gen to `lidraughts/bin/gen`
8. `powershell -executionpolicy bypass -File bin\gen\geoip.ps1`
9. Create `conf/application.conf` with the contents found at: https://github.com/RoepStoep/lidraughts/blob/master/doc/example_application.conf
10. Modify the domain in `application.conf` to be `"l.org"` instead of `"yourdomain.org"`
10. Back in the Command Prompt in the `C:\lidraughts` directory, do `yarn install`
11. Then `.\ui\build.bat`
12. Then `.\bin\dev.bat compile`
13. Modify your hosts file `C:\Windows\System32\drivers\etc\hosts` to include `127.0.0.1 l.org socket.l.org` Note: if you use a domain other than l.org, be sure to modify this step as required, as well as modify the domains in the conf (Configuration) files above and below.
14. Modify your `nginx.conf` file to have the contents found at: https://github.com/RoepStoep/lidraughts/blob/master/doc/example_nginx.conf
15. Replace `path_to_lidraughts_root/public` in `nginx.conf` with `C:/lidraughts/public` Note: if you used a different path, modify this step.
16. Restart (or start) nginx.exe (`cd C:\nginx-1.15.2` -> `start nginx`) Note: If you installed nginx at a different path than `C:\nginx-1.15.2`, modify this step as required.
17. Start MongoDB with `mongod`
18. Start a new `cmd.exe` (Command Prompt) instance as running `mongod` will consume the previous Command Prompt window. Leave the previous Command Prompt with `mongod` in it running.
19. Then navigate to the lidraughts root folder by doing `cd C:\lidraughts`
20. Then execute dev.bat from the lidraughts root folder `.\bin\dev.bat`
21. Then from the lidraughts root folder do `run 9663`
22. Finally, navigate to `l.org` in your browser

You should see the lidraughts homepage and should be able to create and play games. At the time of writing this guide, registering / sign in functionality does not work by following these steps.

If the above steps don't succeed, check that your hosts file doesn't have unnecessary lidraughts/lichess related entries in it. Also check that your firewall allows nginx.exe. Finally, check all paths and configuration files you set up in the steps above for typos and that you followed the steps as closely as possible. Remember that nginx.exe processes must be terminated from the task manager on Windows as there is no `stop nginx` command. When you make changes to your nginx configuration file `nginx.conf`, close the nginx.exe processes and then restart nginx for the changes to take effect.
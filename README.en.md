
Based on a wonderful editor: [VS Code](https://code.visualstudio.com)

This README is only for development, usage and others please see:
* [Forum](https://forum.kendryte.com/)
* [Issue List](https://github.com/kendryte/kendryte-ide/issues)
* [Wiki](https://github.com/kendryte/kendryte-ide/wiki) (working...)

**Never use root or turnoff UAC**

# Prepare for development and release
1. install system requirements:
	1. Windows:
		* Only supports **Windows 10 x64**, with newest patch.
		* [Git](https://git-scm.com/), Must select at least "Run Git from the Windows Command Prompt" during install.
		* Recommend install: GitHub for windows (can not replace original Git, just recommend)
	2. Linux:
		* Only supports newer distro (eg. Ubuntu>=18, Fedora, Arch. Not support: CentOS, old Ubuntu)
		* install package with your package-manager:
		```text
	    bash wget curl tar xz findutils git
	    make gcc-c++ libstdc++ gtk2 libXtst libXScrnSaver GConf2 alsa-lib
	    libsecret-devel libX11-devel libxkbfile-devel
	    wqy-zenhei-fonts wqy-unibit-fonts wqy-bitmap-fonts # locale font
        ```
	3. Mac:
		* Please use a newer version of MAC
		* Install Xcode from AppStore
		* Install homebrew, and run:
		```bash
		brew install coreutils p7zip findutils gnu-tar gnu-sed gawk gnutls gnu-indent gnu-getopt wget md5sha1sum gnutls --with-default-names
		```
		* append line to `~/.bashrc`:
		```bash
		export PATH="/usr/local/opt/coreutils/libexec/gnubin:$PATH"
		```
1. Start a terminal (powershell on windows, not cmd)
1. Clone source code and change dir: `git clone git@github.com:kendryte/kendryte-ide.git && cd kendryte-ide`
1. Load shell profile: 
	1. windows: `.\my-scripts\start.ps1` If you got a permission alert, see [powershell script policy](https://docs.microsoft.com/zh-cn/powershell/module/microsoft.powershell.core/about/about_execution_policies?view=powershell-6)
	1. Linux & Mac: `./my-scripts/start.sh`
1. Wait a minute, we need install some package during first run. When complete, you will see " > The anwser is 42 < "

😘 Every terminal window need to run start.ps1 or start.sh before you do other thing    
😘 Do NOT run another `start` before first one success

## Run IDE from source
1. Open at least 2 terminals
1. **Only first time**, run `install-dependency` and wait it complete. (this is really slow)
1. Run `start-watch` in 1st terminal
1. Wait about 1m, you will see something like "compilation success" (it's green), goto next step
1. Run `start-debug` in 2nd terminal

## Make release
1. release-build
1. wait no more than 30m, build result is in `.release/release-files`
1. If something failed, the log is in `.release/logs` (build.log)

### Note:
* Please do NOT use any root permission. And do not allow UAC elevation. This project contains large amont of 3rd party code. (but we need admin in some case, see wiki for more info)
* You need a quick and large disk. SSD with > 20G free space is ok.

##### Windows note:
* Do not run `yarn add`. modify `package.json` by hand and re-run `install-dependency`.

### Known issues:
* `start.ps1` on Windows is not stable, If it cannot install msbuild, please install it manually: [MSBuild 2015](https://www.microsoft.com/en-us/download/details.aspx?id=48159)
* Linux `release-build` is about to fail. open another terminal, `cd .release/kendryte-ide-xxxxx` and `yarn install`, then `release-build` again.

# License

Copyright (c) Microsoft Corporation. All rights reserved.

Licensed under the [MIT](LICENSE.txt) License.
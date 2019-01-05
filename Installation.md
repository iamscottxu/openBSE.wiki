You can click [here](https://github.com/iamscottxu/BulletScreenEngine/releases/tag/v1.1) to download latest release version. You also can install NPM package using following commands.
```Bash
> npm install bullet-screen-engine
```
If you want rebuild BulletScreenEngine, execute the following command.
```Bash
> cd node_modules/bullet-screen-engine
> npm install
> npm run build
```
You need to installed gulp globally before building it. 
```Bash
> npm install --global gulp
```
>### Tips
>#### Before using NPM, you need to install NodeJS. The installation method is as follows: 
>
>**Mac:**
>
>*Option 1: Homebrew*
>
>After installing [homebrew](https://brew.sh/)
>```Bash
> > brew install node
>```
>*Option 2: Git*
>```Bash
> > git clone git://github.com/nodejs/node.git
> > cd node
> > ./configure
> > make
> > sudo make install
>```
>**Linux:**
>
>*Install via PPA*
>
>Although [Chris Lea's PPA](https://www.ubuntuupdates.org/ppa/chris_lea_nodejs) was once the best way to install node, it is now somewhat out of date.<br>
>The recommended path to install NodeJS is using [Joyent's package manager](https://github.com/nodejs/node-v0.x-archive/wiki/Installing-Node.js-via-package-manager) guide.
>
>*Ubuntu*
>```Bash
> > curl --silent --location https://deb.nodesource.com/setup_6.x | sudo bash -
> > sudo apt-get install --yes nodejs
>```
>*Debian*
>```Bash
> > apt-get install curl
> > curl --silent --location https://deb.nodesource.com/setup_6.x | bash -
> > apt-get install --yes nodejs
>```
>*Red Hat*
>```Bash
> > curl --silent --location https://rpm.nodesource.com/setup | bash -
> > yum -y install nodejs
>```
>**Windows:**
>
>*Install the exe*
>
>Download the [NodeJS executable](https://nodejs.org/en/download/).
>

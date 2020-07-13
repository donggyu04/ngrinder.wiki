# 1. OverView

Currently, nGrinder is svn server itself to manage test scripts. but svn is too old and make strong reliance with nGrinder. so, we added github as another script storage.

# 2. Usage

### 1. `.gitconfig.yml`

If you want to use github storage you must edit `.gitconfig.yml`.
this file can be added at the script selection element.

<img width="600" src="assets/github-script-storage-1.png">

you select `Add GitHub` then the file will be created automatically and a new window will be open for immediate modification.

<img width="800" src="assets/github-script-storage-2.png">

##### 1. Required settings
- name: name of the repository to be displayed in the script selection element.
   - you can add multiple github repository settings. therefore, it must have a unique value.
- owner: owner of repository.
- repo: name of repository.
- access-token: github personal access token.

##### 2. Optional settings
- branch: base branch for searching test scripts.
   - default value is repository default branch.
- base-url: API base URL of github server to access.
   - default value is `https://api.github.com`
   - If you using your own github server, you can change API base URl by this.
   - default value of this setting can be changed by the system configuration of nGrinder.
- script-root: settings root path for searching test scripts.
   - default value is project root.
   - script searching simply proceeds based on file extension .py, .groovy. therefore, all files that has extension will be searched.
     so i recommend to save ngrinder scripts in specific folder and specify that to script-root.

##### 3. Validation
We support you to check if your settings are valid.

<img width="800" src="assets/github-script-storage-3.png">

### 2. Run test with github storage

Let's run test with above settings.

##### 1. Select github storage
   - scripts are cached to minimize github API calls and will be loaded when you open the script selection.
   - if you update github script before the cache expires, you must click the refresh script button.

<img width="600" src="assets/github-script-storage-4.png">

##### 2. Run test

<img width="230" src="assets/github-script-storage-5.png">
<img width="850" src="assets/github-script-storage-6.png">

### 3. Script structure

1. Normal script(Jython, Groovy)
   - Script can be located anywhere in the repository.
      - I recommend that scripts be managed in a subfolder rather than project root.
   - Resources or libraries put in `resources` and `lib` folder of the same depth with test script.

<img width="350" src="assets/github-script-storage-7.png">

2. Maven Groovy script
   - script folder structure has the form **src/main/java/{script}**, and the pom.xml file must exist at the same depth with **src** folder to be recognized as a maven groovy script.
   - Put resources in **resources** folder of same depth with **java** folder.
   - Maven groovy project doesn't have **lib** folder so, if you want to add some libraries for test you can write that in **pom.xml**.
   - If it doesn't fit the maven groovy project structure, it will be recognized as a normal script.

<img width="650" src="assets/github-script-storage-8.png">


# OverView

Currently, nGrinder is svn server itself to manage test scripts. but svn is too old and make strong reliance with nGrinder. so, we added GitHub as another script storage.

# Usage

### 1. `.gitconfig.yml`

If you want to use GitHub storage you must edit `.gitconfig.yml`.
this file can be added at the script selection element.

<img width="600" src="assets/github-script-storage-1.png">

you select `Add GitHub` then the file will be created automatically and a new window will be open for immediate modification.

<img width="800" src="assets/github-script-storage-2.png">

##### 1. Required settings
- name: name of the repository to be displayed in the script selection element.
   - you can add multiple GitHub repository settings. therefore, it must have a unique value.
- owner: owner of repository.
- repo: name of repository.
- access-token: GitHub personal access token.

##### 2. Optional settings
- branch:
- base-url:
- script-root:

### 2. Run test with GitHub storage

### 3. Script structure


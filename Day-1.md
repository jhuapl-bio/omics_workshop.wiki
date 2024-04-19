
## Day 1 Setup and Installations

**Important Note**: All files can be accessed directly in the [GitHub](https://github.com/jhuapl-bio/omics_workshop) or at the website [here](https://jhuapl-bio.github.io/omics_workshop/)

### Installation of Pre-requisites

There should only be 1 requirement to install for Linux users and 2 for both Mac and Windows. 

### Option A: Windows Only. Mac and Linux need to do Option B. 

Steps to get everything:

1. Download the file. Use only **one** of the two options provided here:
   - Install Ubuntu from the [Microsoft Store](https://apps.microsoft.com/detail/9pdxgncfsczv?rtc=1&hl=en-us&gl=US)
   - If that fails then run: [install.bat](https://jhuapl-bio.github.io/omics_workshop/install.bat)
      - Run (double click) `install.bat` in your `Downloads` folder
4. Follow the prompt that opens after some time to add a username and password: Defaults are
   Username: `omics_workshop`
   Password: `omics_workshop`
   However, if you intend to use the system in the future you can set it to whatever information you want. **BE SURE TO REMEMBER THEM**
5. Download the file then open [wsl.bat](https://jhuapl-bio.github.io/omics_workshop/wsl.bat) in your downloads folder. Wait for it to complete and you are done!


### Option B: Mac or Linux

1. Open a terminal
2. Run the commands:
```
wget --no-check-certificate https://github.com/jhuapl-bio/omics_workshop/raw/main/install.sh -O install.sh && bash install.sh
```
4. Wait for the command to complete and you are done!


#### Error - Only run if `commmand not found` is encountered for Mac OS 

If you don't have `wget` on your system try to install it with `brew` 

Make sure you have `brew` by running:

```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Then, run:

```
brew install wget 
```


If you need additional help, see [manual steps](manual_install.MD)

### Updating at any point

If you feel that any install did not complete successfully, you can rerun `install.sh` in the appropriate directory or through `wsl.bat` and type in `y` to prompt a full reinstall OR `n` (default) to just update or install if not installed yet. 

For mac or linux, just rerun your one-line command `wget --no-check-certificate https://github.com/jhuapl-bio/omics_workshop/raw/main/install.sh -O install.sh && bash install.sh`. 

**Hint** you can specify `-f` like `bash install.sh -f` to skip the prompt for y/n on a force install. It will set it to `y` by default. 

## Workshop Material 

**Do not perform the below steps until requested during the specified day**

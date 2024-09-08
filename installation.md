# Installation
This page provides a detailed installation guide for both Windows and Linux machines

## Installing on Linux
1. Download the latest [binary file.](https://github.com/aust21/file-manager/releases/download/v1.1.2-beta/filemanager)
2. Download the [set up script.](https://github.com/aust21/file-manager/blob/main/scripts/linux/setUp.sh)
3. Locate to your downloads directory:
```
cd ~/Downloads
```
4. Make the script executable:
```
chmod +x setUp.sh
```
5. Run the script (make sure you downloaded the binary file first):
```
./setUp.sh
```
## Installing on Windows
1. Download the latest [binary file.](https://github.com/aust21/file-manager/releases/download/v1.1.3/filemanager.exe)
2. Download the [set up script.](https://github.com/aust21/file-manager/blob/main/scripts/windows/setUp.ps1)
3. Open the PowerShell and Locate the script:
```bash
cd $Home\Downloads
```
4. Run the script
```bash
.\setUp.ps1
```

## Troubleshooting
### For Linux

**No such directory error:**
If you get this error associated with `.local` folder try:
1. Creating the directory
```
mkdir ~/.local && cd ~/.local && mkdir bin
```
2. Rerun the script
```
cd ~/Downloads && ./setUp.sh
```

If you get this error, cp: cannot stat '/home/name/Downloads/filemanager': No such file or directory, make sure you have downloaded the binary file before running the script.

### For Windows
**Administration Previlages**
1. If you faced any errors with privileges, you may need to adjust powershell execution policy to run scripts.
```bash
Set-ExecutionPolicy RemoteSigned
```

2. If you face an additional error that contains Set-ExecutionPolicy: Access to the registry key.....try the following:


### Solution 1:

**Open PowerShell without running as administrator**
- Run the command:
```bash
Set-ExecutionPolicy RemoteSigned -Scope Currentuser
```
- Locate the script
```bash
cd $Home\Downloads
```
- Rerun the script
```bash
.\setUp.ps1
```


### Solution 2:

**Open PowerShell as administrator**
- Run the command:
```bash
Set-ExecutionPolicy RemoteSigned
```
- Locate the script
```bash
cd $Home\Downloads
```
- Rerun the script
```bash
.\setUp.ps1
```

### Solution 3:
hopefully this works :)

**Open PowerShell as administrator**
1. Run the command:
```bash
Set-ExecutionPolicy Unrestricted -Scope Process
```
2. Enter R to run
3. Locate the script
```bash
cd $Home\Downloads
```
4. Rerun the script
```bash
.\setUp.ps1
```
## For Developers
1. Clone or [download](https://github.com/aust21/file-manager/archive/refs/heads/main.zip) the project
```
git clone https://github.com/aust21/file-manager.git
```

2. Locate the project and open it, you probably how to do that :)

3. Create a Virtual Environment

For Linux
```
python3 -m venv venv
source venv/bin/activate
``` 
For Windows
```
python -m venv venv
venv\Scripts\activate
```

4. Install the dependancies
```
pip install -r requirements.txt
```

5. Try to improve the code without breaking a lot of stuff :)
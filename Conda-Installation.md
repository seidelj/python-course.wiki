# Windows

Full [instructions](https://docs.conda.io/projects/conda/en/latest/user-guide/install/windows.html).  Otherwise, I have copy and pasted the relevant parts below.

1. Download the installer
    * [Miniconda installer for Windows](https://conda.io/miniconda.html)  Choose the latest Miniconda installer link for your system.
        * To check your system type.  Right click the Windows button and then select Settings.  Under device specifications look for "System Type"

2. Verify installer hashes (if you don't have V4 or later: use [online verifier tool](https://gallery.technet.microsoft.com/PowerShell-File-Checksum-e57dcd67))

    Open PowerShell console and verify the file as follows.

    ```
    PS > cd downloads
    PS > Get-FileHash Miniconda3-latest-Windows-x86_64.exe -Algorithm SHA256
    ```
    A Hash will be output.  Copy that and then check it against the value given [here](https://gallery.technet.microsoft.com/PowerShell-File-Checksum-e57dcd67).

3. Open the .exe file and following the prompts. Accept the system defaults.

4. Test your installation.  Open an Anaconda Prompt and type
    ```
    (base) PS > conda list
    ```

# macOS
# Setup for Windows

* If you don't have Python installed on your system
  1. Go to the official [Python download page for Windows](https://www.python.org/downloads/windows/) and download the binary.
  2. Double click on the downloaded file and install Python for all users, and ensure that Python is added to your path.
     ![Python Installation](https://github.com/coskundeniz/ad_clicker/blob/main/assets/python_installation.png)

* Open a command prompt and run the following commands.

    1. `python -m venv env`
    2. `.\env\Scripts\activate`
    3. `python -m pip install -r requirements.txt`

<br>

* If `python` command gives error on Windows, try with `py`.

* During the third command, if you get the following error

    ![Build error](https://github.com/coskundeniz/ad_clicker/blob/main/assets/build_error.png)

    1. Go to https://visualstudio.microsoft.com/visual-cpp-build-tools/ and download build tools.

        ![Build tools download](https://github.com/coskundeniz/ad_clicker/blob/main/assets/build_tools_download.png)

    2. Run the downloaded exe file.

    3. Click to **Modify** button.

        ![Modify button](https://github.com/coskundeniz/ad_clicker/blob/main/assets/modify_button.png)

    4. Only select the option with C++ in the upper left area and install.

    5. After the installation is completed, run the third command(`python -m pip install -r requirements.txt`) again.

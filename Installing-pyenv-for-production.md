To install pyenv for production, follow these steps:
  * Ensure that the needed dependencies are installed, if they aren't already.
    ```bash
    sudo dnf install git gcc make zlib-devel bzip2-devel readline-devel sqlite-devel openssl-devel tk-devel libffi-devel xz-devel libuuid-devel gdbm-devel libnsl2-devel
    ```


  * Choose an appropriate directory and make sure that exists, such as _opt/pyenv_

    ```bash
    sudo mkdir -p <pyenv_root>
    ```
  * Copy over the files from git
    ```bash
    sudo git clone https://github.com/pyenv/pyenv.git <penv_root>
    ```
  * Choose a version of Python that you want to work with and install it. For the time being 3.14.3 will work. You can install other additional versions afterwards, if you need to.

    ```bash
    PYENV_ROOT=<pyenv_root> sudo <pyenv_root>/bin/pyenv install 3.14.3
    ```

    Note that the above installation is fully self-contained inside of <pyenv_root>

To install pyenv for production, follow these steps:

  * Choose an appropriate directory and make sure that exists, such as _opt/pyenv_

    ```bash
    sudo mkdir -p <penv_root>
    ```
  * Copy over the files from git
    ```bash
    sudo git clone https://github.com/pyenv/pyenv.git <penv_root>
    ```
  * Choose a version of Python that you want to work with and install it. For the time being 3.14.3 will work.

    ```bash
    PYENV_ROOT=<penv_rooot> sudo <penv_root>/bin/pyenv install 3.14.3
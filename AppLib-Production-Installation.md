### Fetch the AppLib python wheel from git hub

```bash
cd /tmp
wget https://github.com/quorit/ticketweb/releases/download/<version_code>/ticketweb_applib_waltonm-<version_code>-py3-none-any.whl
```

### Promote yourself to the root user
```bash
sudo -s
```
### Activate the virtual environment you will be using for your application install

```bash
source <venv_root>/bin/activate
```

### install the application library
```bash
pip install ticketweb_applib_waltonm-<version_code>-py3-none-any.whl
```

### deactivate the virtual environment
```bash
deactivate
```

### demote yourself from root
```bash
deactivate
```
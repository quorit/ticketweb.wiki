### Activate the development Python virtual environment.

source "$TICKETWEB_DEVEL_VENV_ROOT/bin/activate"

### Register the app

```bash
ticketweb-authsystem-register-app <app_name>
```

### Deactivate the Python virtual environment.

### Restart the auth system server (if you are running it at this time).

If you are running the auth server, you should stop and restart it. In the terminal window in which it is running do the following:

  1. Stop the server using CTRL-C
  2. Restart the server
     ```bash
     ticketweb-devel-authsystem-api-server
     ```




```bash
deactivate
```
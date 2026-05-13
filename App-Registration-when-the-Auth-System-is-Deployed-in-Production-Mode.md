### Promote yourself to the root user

```bash
sudo -s
```

### Activate the production Python virtual environment in which the Auth System is installed.

```bash
source <venv_root>/bin/activate
```

### Register the app

```bash
ticketweb-authsystem-register-app <app_name>
```

### Deactivate the Python virtual environment.

```bash
deactivate
```

### Restart the authsystem service

```bash
systemctl restart ticketweb-authsystem-server@<build_id>.service
```

### Demote yourself back to being a standard user.
```bash
exit
```

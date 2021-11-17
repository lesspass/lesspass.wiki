# Save Profiles

> A python script using lib [requests](python-requests.org) and LessPass to save password profiles in a `json file

## Requirements

Install python `requests` and `lesspass`:

```sh
python3 -m venv /tmp/venv
source /tmp/venv/bin/activate
python3 -m pip install requests lesspass
```

## Script

Create `save_profile.py` file with following content

```python
import os
import sys
import getpass

import requests

from lesspass.password import generate_password


email = input("LessPass email:")
master_password = getpass.getpass("LessPass master password:")
if not email or not master_password:
    print("email and master_password are mandatory")
    sys.exit(1)
source_url = "https://api.lesspass.com/"
default_lesspass_profile = {
    "site": "lesspass.com",
    "login": email,
    "lowercase": True,
    "uppercase": True,
    "digits": True,
    "symbols": True,
    "length": 16,
    "counter": 1,
}
encrypted_password = generate_password(default_lesspass_profile, master_password)
r = requests.post(
    f"{source_url}auth/jwt/create/",
    json={"email": email, "password": encrypted_password},
)
if r.status_code != 200:
    print("wrong email and/or master_password")
    sys.exit(1)
token = r.json()["access"]
r = requests.get(f"{source_url}passwords/", headers={"Authorization": "JWT %s" % token})

with open("profiles.json", "w") as f:
    f.write(r.text)
print("password profiles saved in profiles.json")
```

## Usage

Run the script 

    /tmp/venv/bin/python3 save_profile.py
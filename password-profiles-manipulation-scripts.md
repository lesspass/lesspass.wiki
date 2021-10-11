
## Here a python script using lib [requests](python-requests.org) to save password profiles in a json file:

1. install python `requests`

```
python -m pip install requests
```

2. write and edit this script in `save_profile.py` file and run `python3 save_profile.py`

```
import requests

EMAIL = '<replace_me>'
PASSWORD = '<replace_me>'
SOURCE_URL = 'https://api.lesspass.com/'
r = requests.post(f'{SOURCE_URL}auth/jwt/create/', json={'email': EMAIL, 'password': PASSWORD})
token = r.json()['access']
r = requests.get(f'{SOURCE_URL}passwords/', headers={'Authorization': 'JWT %s' % token})

with open('profiles.json', 'w') as f:
    f.write(r.text)
print('password profiles saved in profiles.json')
```

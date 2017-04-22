⚠️ you need to understand those scripts before running it.

## Here a python script using lib [requests](python-requests.org) to save password profiles in a json file:

1. install python `requests`

```
python -m pip install requests
```

2. write and edit this script in `migration.py` file and run `python migration.py`

```
import requests

EMAIL = '<replace_me>'
PASSWORD = '<replace_me>'
SOURCE_URL = 'https://lesspass.com/'
r = requests.post('%sapi/tokens/auth/' % SOURCE_URL, json={'email': EMAIL, 'password': PASSWORD})
token = r.json()['token']
r = requests.get('%sapi/passwords/' % SOURCE_URL, headers={'Authorization': 'JWT %s' % token})

with open('profiles.json', 'w') as f:
    f.write(r.text)
print('password profiles saved in profiles.json')
```

## Here another python script to transfert password profiles from one LessPass Database to another LessPass Database:

```
import requests

EMAIL = '<replace_me>'
PASSWORD = '<replace_me>'
SOURCE_URL = 'https://lesspass.com/'
DESTINATION_URL = 'https://lesspass.com/'
r = requests.post('%sapi/tokens/auth/' % SOURCE_URL, json={'email': EMAIL, 'password': PASSWORD})
token = r.json()['token']
r = requests.get('%sapi/passwords/' % SOURCE_URL, headers={'Authorization': 'JWT %s' % token})

passwordProfiles = r.json()['results']
for profile in passwordProfiles:
    r = requests.post('%sapi/passwords/' % DESTINATION_URL,
                      headers={'Authorization': 'JWT %s' % token},
                      json={
                          'lowercase': profile['lowercase'],
                          'numbers': profile['numbers'],
                          'login': profile['login'],
                          'counter': profile['counter'],
                          'uppercase': profile['uppercase'],
                          'length': profile['length'],
                          'site': profile['site'],
                          'version': profile['version'],
                          'symbols': profile['symbols'],
                      })
print('password profiles uploaded to %s' % DESTINATION_URL)
```
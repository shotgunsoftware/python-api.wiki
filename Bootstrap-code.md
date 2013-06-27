### Install Code
git clone <python-api-url> <folder-name>
cd <folder-name>

sudo python setup.py install

### create python file: <your-script-name>.py

```python
from shotgun_api3 import Shotgun
SERVER_PATH = 'http://shotgun.examplestudio.com' # change this to https if your studio uses SSL
SCRIPT_USER = 'trigger_script'
SCRIPT_KEY = '2350acafb1826c92e4121986fe663043b77bb8da'
sg = Shotgun(SERVER_PATH, SCRIPT_USER, SCRIPT_KEY)
```

# Install
It is recommended to install the library via pip:

```bash
pip install papys
```
# Hello world!
Create a project folder and create an empty Python file:

```bash
mkdir my-papys-app
cd my-papys-app
touch my-app.py
```

Open my-app.py with the code editor of your choice. Insert the following code and save the file:

```python
import papys.core as papys
import papys.server as dev_server
from papys.route import PRoute as R
from papys.actions.statics import StaticJsonAction as JsonA
from papys.http_methods import GET

route = R("/hello") >> [(GET, JsonA("Greet", {"message": "Hello world!"}))]

papys.add_route(route)


def test_app(env, func):
    return papys.app(env, func)


dev_server.run(test_app)
```
Execute your programm:
```bash
python my-app.py
```

Perhaps the current version of Python must be called with "python3".

Now you can open the browser and display the following URL:
http://localhost:8000/hello

That is all. Congratulations, you have created your first Papys application!

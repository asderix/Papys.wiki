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
\
\
**That is all. Congratulations, you have created your first Papys application!**

# Use in production
The way shown above to run the application is only recommended for testing and development purposes. Papys is a WSGI compatible library and should always be executed with a WSGI server intended for production. Known such servers are [Gunicorn](https://gunicorn.org/) or [uWSGI](https://uwsgi-docs.readthedocs.io/en/latest/). The execution with such a server is very simple. Our hello world application looks like this:

```python
import papys.core as papys
from papys.route import PRoute as R
from papys.actions.statics import StaticJsonAction as JsonA
from papys.http_methods import GET

route = R("/hello") >> [(GET, JsonA("Greet", {"message": "Hello world!"}))]

papys.add_route(route)

def test_app(env, func):
    return papys.app(env, func)
```

It's  equal but without the dev_server.
\
\
No you can install Gunicorn and run the application as follows:

```bash
pip install gunicorn
gunicorn -w 4 -b 127.0.0.1:8000 my-app:test_app
```
my-app is the Python file name of your application without the file ending (.py) and test_app is the wrapper function of the papys.app function.

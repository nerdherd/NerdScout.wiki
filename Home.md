# A Guide to NerdScout
## The Official NerdScout Documentation

Welcome to NerdScout, the *FIRST* Robotics Competition scouting app of FRC Team 687, The Nerd Herd!

## Style Guide

For Python, follow [PEP 8](https://peps.python.org/pep-0008/) except for the following modifications:

- Do not break lines for the sake of length. Break lines for seperate statements or for clarity.
- Use double quotes when possible.
- Add whitespace between all operators.
- Docstrings follow the following format:
```python
"""
Summary of function

Inputs:
- name1 (type1): description
- name2 (type2): description
- ...

Returns:
- type1: description
- type2: description
- ...
"""
```
- Use camelCase for functions and variables.
- Format with [Black](https://github.com/psf/black), following this styleguide.

TODO: Add frontend style guide

## An Introduction to Flask

NerdScout uses [Flask](https://flask.palletsprojects.com/), a Python web framework by Pallets. At its core, Flask allows us to define functions which are run when certain HTTP requests are recieved by the server. Take this example:
```python
@app.route("/")
def index():
    if "username" in session:
        username = session["username"]
    else:
        username = None
    return render_template("index.html", username=username)
```
In this block, we define the response for the route `/`, or the index page of the website. Whenever a request for `/` is recieved, the server will run `index()` then respond with the output of `render_template("index.html", username=username)`. So, what does `render_template` do?

### Jinja templates

Every webpage of NerdScout is defined by a [Jinja 2](https://jinja.palletsprojects.com/en/stable/) HTML template. In the previous example, `render_template` uses the `index.html` template found within the `/templates` directory of NerdScout. 

Jinja templates are mostly regular HTML, but with some parts that can dynamically change depending on what is passed into `render_template`. For example, when we pass in `username=username`, the template now has a variable called `username` which it can use. 

Jinja can insert variables or other information using the format:
```
{{ statement }}
``` 
This statement could be as simple as a single variable, or it could be an if statement, or it could include formatting.

Jinja also has support for if statements, loops, and variables defined within the template. This is done with the format:
```
{% statement %}
```
Here are a few examples:
```jinja
{% if foo %}
    <h1>Hello</h1>
    {# is in the file if foo is true #}
{% else %}
    <h1>World</h1>
    {# in in the file if foo is false #}
{% endif %}
```
```jinja
<ul>
    {% for i in range(1,6) %}
        <li>abaca {{ i }}</li>
        {# creates 5 li with the text abaca then the number i #}
    {% endfor %}
</ul>
```
```jinja
{% set foo = "bar" %}
<div>
...
</div>
<p>{{ foo }}</p> {# becomes bar #}
```


    
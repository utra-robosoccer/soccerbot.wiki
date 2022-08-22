Documentation Site https://soccerbot.readthedocs.io/en/latest/
Documentation Management site https://readthedocs.org/projects/soccerbot/

Syntax
- https://www.sphinx-doc.org/en/master/usage/restructuredtext/index.html
- https://myst-parser.readthedocs.io/en/latest/syntax/syntax.html

Global configuration
- https://docs.readthedocs.io/en/stable/config-file/index.html

Add new content
- Navigate in terminal to the `docs` folder
- ```pip3 install -r requirements.txt```
- ```make html```
- Edit the index.rst(.. toctree::) section to add/modify a new page
- Add a new file file.rst or file.md to create a section
    - The rst extension allows insertion of different sphinx plugins
- Run make html
- Open the HTML in _build/html/index.html to see your new page


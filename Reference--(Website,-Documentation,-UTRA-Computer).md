Documentation and Website https://utra-robosoccer.github.io/soccerbot/

Autodocumentation workflow https://github.com/utra-robosoccer/soccerbot/blob/master/.github/workflows/auto_documentation.yml

Syntax
- https://www.sphinx-doc.org/en/master/usage/restructuredtext/index.html
- https://myst-parser.readthedocs.io/en/latest/syntax/syntax.html

Global configuration
- https://docs.readthedocs.io/en/stable/config-file/index.html

Add new content
```bash
cd docs
pip3 install -r requirements.txt
make html
```
Open the HTML in _build/html/index.html to see your page

### Access UTRA Computer (Anydesk)
http://deb.anydesk.com/howto.html
```bash
sudo wget -qO - https://keys.anydesk.com/repos/DEB-GPG-KEY | sudo apt-key add -
sudo echo "deb http://deb.anydesk.com/ all main" > /etc/apt/sources.list.d/anydesk-stable.list
sudo apt update
sudo apt install anydesk
```
Obtain password from https://docs.google.com/document/d/1eJVmYDuQD8JyMIl4DCIleO53GXAQwRqBPCAXFO6W6mQ/edit#

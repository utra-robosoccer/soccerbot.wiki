### Documentation and Website

- Website https://utra-robosoccer.github.io/soccerbot/
- Auto documentation workflow - https://github.com/utra-robosoccer/soccerbot/blob/master/.github/workflows/auto_documentation.yml
- Syntax
  - https://www.sphinx-doc.org/en/master/usage/restructuredtext/index.html
  - https://myst-parser.readthedocs.io/en/latest/syntax/syntax.html
- Add new content
```bash
cd docs
pip3 install -r requirements.txt
make html
```
Open the HTML in _build/html/index.html to see your page

### Setup AnyDesk (Access UTRA Computer)
Reference: http://deb.anydesk.com/howto.html
```bash
sudo wget -qO - https://keys.anydesk.com/repos/DEB-GPG-KEY | sudo apt-key add -
echo "deb http://deb.anydesk.com/ all main" | sudo tee /etc/apt/sources.list.d/anydesk-stable.list
sudo apt update
sudo apt install anydesk
```
For Access to the UTRA Computer, Obtain credentials from https://docs.google.com/document/d/1eJVmYDuQD8JyMIl4DCIleO53GXAQwRqBPCAXFO6W6mQ/edit#

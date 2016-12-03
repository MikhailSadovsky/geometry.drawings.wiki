## Installation steps

* Clone ostis geometry system: <br>
  git clone https://github.com/geometryostis/geometry.ostis.git
* cd geometry.ostis/scripts
* Execute prepare script for loading dependencies and configuration <br>
  ./prepare.sh
* cd geometry.ostis/geometry.drawings
* git checkout geogebra_integration
* Geogebra components configuration: <br>
  Download geogebra component from https://www.dropbox.com/sh/zjzc7kyfghycq5a/AACgtBBJt3Xid8c4izNKL9qwa?dl=0 <br>
  Unzip and copy to geometry.ostis/sc-web/client/static/common <br>
  Open geometry.ostis/sc-web/client/templates/components.html <br>
  Add line: <br> `<script type="text/javascript" charset="utf-8" src="/static/common/deployggb.js"></script>`
* cd geometry.ostis/scripts
* Execute update drawings component script <br>
  ./update_component.sh
* Execute knowledge base building script <br>
  ./build_kb.sh

## Running steps
* cd geometry.ostis/scripts
* ./run_sctp.sh
* Open new terminal (Shift+Ctrl+T)
* ./run_scweb.sh

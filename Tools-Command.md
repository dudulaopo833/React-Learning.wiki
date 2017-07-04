npm install -g yo
yo --version
npm install -g generator-react-webpack
npm ls -g --depth=1 2>/dev/null | grep generator- 
npm ls -g 树状图列出安装了什么包， --depth=1 只列出第一层的 ， 2>/dev/null 如果有错误就指向空包， grep generator- 查找以generator-开头的包


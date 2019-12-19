## React.js app installation
### 1. node.js current version [download ](https://nodejs.org/en/)
### 2. Visual Studio code editor [download](https://code.visualstudio.com/)
    Recommended extensions
       1. Prettier
       2. ESLint
       3. Git extension pack
       4. Bracket Pair Colorizer
       5. ES7 React/Redux/GraphQL/React-Native snippets
       6. Auto Rename Tag

### 3. React.js app [setup](https://www.robinwieruch.de/react-js-macos-setup)
       1. npm install -g create-react-app
       *  MAC USERS: sudo npm install -g create-react-app
       2. npm react –version
       3. npx create-react-app my-app (new react folder creation)
       4. cd my-app
       5. npm start
### 4. Install Babel from your app project (Babel is a JavaScript compiler) [Preset react](https://babeljs.io/docs/en/babel-preset-react)
       npm install --save-dev @babel/preset-react
       * MAC USERS: sudo npm install --save-dev @babel/preset-react 
## my-app dependencies
      * MAC USERS USE sudo before npm
      1. sudo npm install react-bootstrap
      2. sudo npm install react-bootstrap-wizard
      3. sudo npm install react-dom
      4. sudo npm install react-helmet
      5. sudo npm install react-router-dom
      6. sudo npm install react-scripts
### 5. Learn react
1. [reacttraining.com](https://reacttraining.com/react-router/web/guides/quick-start)
2. [reactjs.org](https://reactjs.org/docs/getting-started.html)
### 6. Add Dynamic Meta Tags
* [Example 1](https://www.kapwing.com/blog/how-to-add-dynamic-meta-tags-server-side-with-create-react-app/) 
### 7. React Developer Tools
* [Chrome](https://chrome.google.com/webstore/detail/react-developer-tools/fmkadmapgofadopljbjfkapdkoienihi?hl=en)
* [Firefox](https://addons.mozilla.org/en-US/firefox/addon/react-devtools/)
### 8. React Frameworks
1. [material-ui.com](https://material-ui.com/) UI Framework
2. [React bootstrap 4](https://react-bootstrap.github.io/) UI Framework
3. [React Bootstrap 4](https://react-bootstrap-table.github.io/react-bootstrap-table2/docs/bootstrap4.html) Table Framework
4. Redux ([Hooks vs. Redux](https://medium.com/javascript-scene/do-react-hooks-replace-redux-210bab340672))

### 9.Folder structure 
    SOURCE:
         Pages: all page level components 
             CSS
             JS
         Components: all other components 
               CSS
               JS
         Service:
         Json:
         Utility:
         Images:
    Unit Test:

### 10.AJAX Request in React using axios:
        useEffect(() => {
    axios.get(
      'https://api.glygen.org/protein/list?query={"id":"2f5f963be06fd39152da2a54508a9935","offset":1,"limit":20,"sort":"uniprot_canonical_ac","order":"asc"}'
    ).then(({ data }) => {
     


      setData(data.results);
   
    });
  }, 
  []);
       
    

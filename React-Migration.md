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
**Proposal 1**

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

**Proposal 2** 

[React Folder structure proposal](https://docs.google.com/document/d/10msy5PJkh3l0mD-L04chshJd_w2CCWlyDmcpJZ48bpI/edit) You can edit it in the google doc. or add your own ideas to it by creating "version2". Tatiana

### 10.AJAX Request in React using axios:
        useEffect(() => {
    axios.get(
      'https://api.glygen.org/protein/list?query={"id":"2f5f963be06fd39152da2a54508a9935","offset":1,"limit":20,"sort":"uniprot_canonical_ac","order":"asc"}'
    ).then(({ data }) => {
     


      setData(data.results);
   
    });
  }, 
  []);
       
### 10.React Deployment strategy:
       1. Docker

### 11.React Common ws invocation:
       1. Everyone will use a common component/function to invoke WS/AJAX calls.

### 12.React semantic url - routing for web pages:
       1. We will use <Route> a "react-router-dom" component and parameters to implement semantic url.
       2. We will use semantic url for glycan pages, below are some examples.
          1. /protein_search.html -> /protein/search
          2. /glycan_search.html -> /glycan/search
          3. /protein_list.html?id=5888f93bcb91e2f2e807ef5bc4b1858e 
             -> /protein/list/5888f93bcb91e2f2e807ef5bc4b1858e
          4. /glycan_list.html?id=adc1a1030ce36ce29287fe023aa8cdec
             -> /glycan/list/adc1a1030ce36ce29287fe023aa8cdec
          5. /protein_detail.html?uniprot_canonical_ac=P14210-1
             -> protein/P14210-1
          6. /glycan_detail.html?glytoucan_ac=G17689DH
             -> /glycan/G17689DH

### 12.React state management:
       1. Privacy settings (session, tabs, pages)
          -> Session. User privacy settings need to be remembered across browser sessions. 
             Can use local storage for that.
       2. Browsing history, such as list page ID on a details page (pages, tabs?)
          -> We should not provide breadcrumbs on details page as usually semantic url pages do not have 
             breadcrumbs. Another option is to provide breadcrumbs for list and details page when user is in 
             same tab but dont provide that option when user opens the details page in new tab. As list id is 
             not persistent in db for long time breadcrumbs on details pages will be invalid if user bookmarks 
             the page. But if user opens the list or details page in the same tab we can use react state 
             management for breadcrumbs. Another option is to show a “back” link instead of breadcrumbs on the 
             same tab and dont show it on different tab. For now we will not show breadcrumbs.
       3. Basket/Cart (pages, tabs, session?)
          -> Session. User cart data need to be remembered across browser sessions. 
             Can use local storage or IndexedDb (for large data).
       4. Column selection on the list page.
          -> Session. User column selections need to remembered across browser sessions. 
             Can use local storage or IndexedDb (for large data).

### 13.React Unit testing
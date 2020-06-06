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
      7. sudo npm install @material-ui/core
      8. sudo npm install @material-ui/icons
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
5. [Radium](https://formidable.com/open-source/radium/) is a popular package for React which allows us to use inline styles with sudo selectors (:hover) and media queries (@ media).
`sudo npm install --save radium`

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

### 10. React ws invocation
       1. AJAX Request in React using axios:
       useEffect(() => {
    setProtienListId(props.protienListId);

    const getProtienListData = axios.get(
      `https://api.glygen.org/protein/list?query={"id":"${props.protienListId}","offset":1,"limit":100,"sort":"uniprot_canonical_ac","order":"asc"}`
    );
    
    getProtienListData.then(({ data }) => {
      if (data.code) {
        console.log(data.code);
        // displayErrorByCode(data.code);
        // activityTracker("error", id, "error code: " + data.code + " (page: " + page + ", sort: " + sort + ", dir: " + dir + ", limit: " + limit + ")");
      } else {
        // place to change values before rendering
        setData(data.results);
        setQuery(data.query);
        setPagination(data.pagination);
      }
    });

    getProtienListData.catch(({ response }) => {
      alert(JSON.stringify(response))
    });
  }, 
    []);

       2. React common ws invocation:
          1. Everyone will use a common component/function to invoke WS/AJAX calls.
 
### 11.React Deployment strategy:
       1. Docker

### 12.React semantic url - routing for web pages:
       1. We will use <Route> a "react-router-dom" component and parameters to implement semantic url.
       2. We will use semantic url for glycan pages, below are examples.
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
          7. /quick_search.html -> /quick/search
          8. /index.html -> /index
          9. /index.html#tryMe -> /index#tryMe
          10. /about.html -> /about
          11. /contact.html -> /contact
          12. /feedback.html -> /feedback
          13. /quick_search.html -> /quick/search
          14. /how_to_cite.html -> /how_to_cite
          15. /media.html -> /media
          16. /resources.html -> /resources
          17. /frameworks.html -> /frameworks
          18. /protvista_index.html?uniprot_canonical_ac=P14210-1&listID=5888f93bcb91e2f2e807ef5bc4b1858e
              -> -> protvista/P14210-1
          19. /glygen_settings.html -> /settings
          20. /global_search_result.html?search_query=G17689DH
              -> /global/search_result
          21. /disclaimer.html -> /disclaimer
          22. /privacy_policy.html -> /privacy_policy
          23. /reset_settings.html -> /reset_settings
          24. /homolog_alignment.html?uniprot_canonical_ac=P14210- 
              1&listID=3cd22aa308c52c8c709aee045e1c55e3&alignment=homologset.oma 
              -> /homolog_alignment/P14210-1/homologset.oma
          25. /isoform_alignment.html?uniprot_canonical_ac=P14210- 
              1&listID=3cd22aa308c52c8c709aee045e1c55e3&alignment=isoformset.uniprotkb
              -> /isoform_alignment/P14210-1/isoformset.uniprotkb
          26. /quick_protein_list.html?id=dc6c48316a12e3f4a3bcb0bd4b9e0d76&question=QUESTION_1
              -> /quick_protein/list/5888f93bcb91e2f2e807ef5bc4b1858e/QUESTION_1
          27. /locus_list.html?id=dc6c48316a12e3f4a3bcb0bd4b9e0d76&question=QUESTION_3
              -> /locus/list/dc6c48316a12e3f4a3bcb0bd4b9e0d76/QUESTION_3
          28. /protein_orthologus.html?id=7db9220fe2a58c1b7724ec1a582c08c5&question=QUESTION_4
              -> /protein_orthologus/list/7db9220fe2a58c1b7724ec1a582c08c5/QUESTION_4
          29. /quick_glycan_list.html?id=c206386ebc720a6f3dbe70d3e623267f&question=QUESTION_6
              -> /quick_glycan/list/c206386ebc720a6f3dbe70d3e623267f/QUESTION_6

### 13.React state management:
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
             same tab and dont show it when page is opened in different tab. For now we will not show breadcrumbs and show “back” link instead.
       3. Basket/Cart (pages, tabs, session?)
          -> Session. User cart data need to be remembered across browser sessions. 
             Can use local storage or IndexedDb (for large data).
       4. Column selection on the list page.
          -> Session. User column selections need to be remembered across browser sessions. 
             Can use local storage or IndexedDb (for large data).

### 14.React Unit testing
       1. React testing: 
          https://testing-library.com/docs/intro
          https://reactjs.org/docs/testing-recipes.html#mocking-modules
       2. Initially we should implement page-level test cases that simulate user scenarios.
       3. In the next phase implement component-level test cases as required.
       4. Test component should be integrated into a release cycle to automate test execution. This will help in
          minimizing release cycle time.
### 15. Useful Resources & Links
  1. Using CSS Modules in create-react-app [Info 1](https://glenmaddern.com/articles/css-modules), [Info 2](https://medium.com/nulogy/how-to-use-css-modules-with-create-react-app-9e44bec2b5c2), [Info 3](https://github.com/css-modules/css-modules)   
  2. [Framer-motion](https://www.framer.com/api/). Read [article](https://medium.com/better-programming/smooth-animations-with-react-and-framer-motion-c272b6f22f67)
  3. Sidebar with subitems. [Article](https://dev.to/jsmanifest/create-a-modern-dynamic-sidebar-menu-in-react-using-recursion-36eo)
  4. Google metadata length [Article](https://www.tutorialrepublic.com/faq/what-is-the-maximum-length-of-title-and-meta-description-tag.php)
  5. [React-iframe](https://www.npmjs.com/package/react-iframe)
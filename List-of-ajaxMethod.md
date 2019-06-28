
<table class="tg">
  <tr>
    <th class="tg-yw4l"><b>             Page</b></th>
    <th class="tg-yw4l"><b>            RequestMethod</b></th>
    <th class="tg-yw4l"><b>URL/API</b></th>
  </tr>
  <tr>
    <td class="tg-yw4l">Globle Search</td>
    <td class="tg-yw4l">GET</td>
    <td class="tg-yw4l">Globalsearch API</td>
  </tr>
<tr>
    <td class="tg-yw4l">All other Searches Page</td>
    <td class="tg-yw4l">GET</td>
    <td class="tg-yw4l">Glycan/Protein Search_init API</td>
  </tr>
<tr>
    <td class="tg-yw4l">All other Searches Page</td>
    <td class="tg-yw4l">POST</td>
    <td class="tg-yw4l">Glycan/Protein Search API</td>
  </tr>
  <tr>
    <td class="tg-yw4l">All List Page</td>
    <td class="tg-yw4l">POST</td>
    <td class="tg-yw4l">Glycan/Protein List API</td>
  </tr>
 <tr>
    <td class="tg-yw4l">All Detail Page</td>
    <td class="tg-yw4l">POST</td>
    <td class="tg-yw4l">Glycan/Protein Detail API</td>
  </tr>
</table>



     
* POST is also more secure than GET, because you aren't sticking information into a URL.
* Using GET as the method for an HTML form that collects a password or other sensitive information is not the best idea.
* Use GET when it's safe to allow a person to call an action.
* POST can transmit a larger amount of information than GET. 'POST' has no size restrictions for transmitted data, whilst 'GET' is limited to 2048 characters.
* Use POST for destructive actions such as creation, editing, and deletion, because you can't hit a POST action in the address bar of your browser


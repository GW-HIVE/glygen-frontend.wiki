
<table class="tg">
  <tr>
    <th class="tg-yw4l"><b>             URL/API</b></th>
    <th class="tg-yw4l"><b>            RequestMethod</b></th>
    <th class="tg-yw4l"><b>Pages</b></th>
  </tr>
  <tr>
    <td class="tg-yw4l">Globle_Search_API</td>
    <td class="tg-yw4l">GET</td>
    <td class="tg-yw4l">Globle Search</td>
  </tr>
 <tr>
    <td class="tg-yw4l">Glycan_Search_init_API</td>
    <td class="tg-yw4l">GET</td>
    <td class="tg-yw4l">Glycan_Search page</td>
  </tr>
 <tr>
    <td class="tg-yw4l">glycan_search_simple_API</td>
    <td class="tg-yw4l">POST</td>
    <td class="tg-yw4l">Glycan_Search page</td>
  </tr>
 <tr>
    <td class="tg-yw4l">Glycan_Search_API</td>
    <td class="tg-yw4l">POST</td>
    <td class="tg-yw4l">Glycan_Search page</td>
  </tr>
 <tr>
    <td class="tg-yw4l">Protein_Search_init_API</td>
    <td class="tg-yw4l">GET</td>
  <td class="tg-yw4l">Protein_Search page, GlycoProtein_Search page</td>
  </tr>
 <tr>
    <td class="tg-yw4l">Protein_search_simple_API</td>
    <td class="tg-yw4l">POST</td>
   <td class="tg-yw4l">Protein_Search page, GlycoProtein_Search page</td>
  </tr>
 <tr>
    <td class="tg-yw4l">Protein_Search_API</td>
    <td class="tg-yw4l">POST</td>
    <td class="tg-yw4l">Protein_Search page, GlycoProtein_Search page</td>
  </tr>
 <tr>
    <td class="tg-yw4l">Glycan_list_API</td>
    <td class="tg-yw4l">POST</td>
    <td class="tg-yw4l">Glycan_list, QuickGlycan_list_page</td>
  </tr>
 <tr>
    <td class="tg-yw4l">Protein_list_API</td>
    <td class="tg-yw4l">POST</td>
    <td class="tg-yw4l">Protein_list, QuickProtein_list_page, GlycoProtein_list</td>
  </tr>
 <tr>
    <td class="tg-yw4l">Protein_Detail_API</td>
    <td class="tg-yw4l">POST</td>
    <td class="tg-yw4l">Protein_Detail_page, GlycoProtein_Detail_page</td>
  </tr>
 <tr>
    <td class="tg-yw4l">Glycan_Detail_API</td>
    <td class="tg-yw4l">POST</td>
    <td class="tg-yw4l">Glycan_Detail_page</td>
  </tr>
 <tr>
    <td class="tg-yw4l">Motif_Detail_API</td>
    <td class="tg-yw4l">POST</td>
    <td class="tg-yw4l">Motif_Detail_page</td>
  </tr>
<tr>
    <td class="tg-yw4l">Usecases_API</td>
    <td class="tg-yw4l">POST</td>
    <td class="tg-yw4l">Quick_search_page</td>
  </tr>
<tr>
    <td class="tg-yw4l">Typeahead_API</td>
    <td class="tg-yw4l">POST</td>
    <td class="tg-yw4l">All_Search_page</td>
  </tr>
<tr>
    <td class="tg-yw4l">Log_API</td>
    <td class="tg-yw4l">POST</td>
    <td class="tg-yw4l">ALL Pages</td>
  </tr>
<tr>
    <td class="tg-yw4l">AUTH_API</td>
    <td class="tg-yw4l">POST</td>
    <td class="tg-yw4l">ALL Pages</td>
  </tr>
<tr>
    <td class="tg-yw4l">Contact_API</td>
    <td class="tg-yw4l">POST</td>
    <td class="tg-yw4l">ALL Pages, Feedback widget </td>
  </tr>
</table>     
* POST is also more secure than GET, because you aren't sticking information into a URL.

* Using GET as the method for an HTML form that collects a password or other sensitive information is not the best idea.

*  Use GET when it's safe to allow a person to call an action.

*  POST can transmit a larger amount of information than GET. 'POST' has no size restrictions for transmitted data, whilst 'GET' is limited to 2048 characters.

* Use POST for destructive actions such as creation, editing, and deletion, because you can't hit a POST action in the address bar of your browser


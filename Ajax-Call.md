# Ajax Call:

function ajaxListSuccess(data) {
    // console.log(data);
    //console.log(data.code);
    if (data.code) {
        console.log(data.code);
        displayErrorByCode(data.code);
    } else {
        

        var $table = $('#gen-table');
        var items = [];
        if (data.results) {
            for (var i = 0; i < data.results.length; i++) {
                var glycan = data.results[i];
                items.push({
                    id: glycan.id,
                    mass: glycan.mass,
                    number_proteins: glycan.number_proteins,
                    number_enzymes: glycan.number_enzymes,
                    number_sugar: glycan.number_sugar,
                    iupac: glycan.iupac,
                    glycoct: glycan.glycoct
                });
            }
        }

        $table.bootstrapTable('removeAll');
        $table.bootstrapTable('append', items);

        buildPages(data.pagination);

        buildSummary(data.query);

        document.title='glycan-list';
        lastSearch = data;
    }

}

/// ajaxFailure is the callback function when ajax to GWU service fails
function ajaxListFailure() {
//  $('#error-message').show();
    displayErrorByCode('server_down');
}

/**

function LoadDataList() {

 var ajaxConfig = {
 dataType: "json",
 url: getWsUrl("list"),
 data: getListPostData(id, page, sort, dir, limit),
 method: 'POST',
 success: ajaxListSuccess,
 error: ajaxListFailure
 };


 // make the server call
 $.ajax(ajaxConfig);
}

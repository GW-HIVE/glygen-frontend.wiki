**Summary table center alignment for list pages.**
* In list.html files I removed  class="col-sm-9" in `<tbody>`

Before: `<tbody class="col-sm-9">`

After: `<tbody>`

* In list.css file

I removed class
      `.table tbody {
          width: 50%;
      }`

Updated class to `.table {
    background-color: #fff;
    margin-left: auto;
    margin-right: auto;
    width: 50%;
}`
ebad27fe65f78c1b543ca8103c15033bd79ea15f
***
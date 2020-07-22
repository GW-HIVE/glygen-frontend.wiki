## Instructions to use the PageProofer feedback tool
In order to able to give feedback on any page of the website, we have incorporated a live feedback tool, PageProofer. To use this tool you need to login to its website with the credentials below and then the option to give feedback will show up in the bottom right corner of both our [test](http://tst.glygen.org/) and [beta](http://beta.glygen.org/) websites.


Login details for PageProofer: 
* URL: https://app.pageproofer.com/
* e-mail: myGlyGen@gmail.com
* password: Myglygen@19


It is fairly easy to use the tool. To see a demo on how to use the tool [click here](https://pageproofer.com/demo)


Note: When you click on the screenshot button, please wait for a few seconds, as the feedback pop-up will disappear, take a screenshot and then reappear.


Page proofer beta and test changes to be made are shown below. Make sure you use proper test and beta link.

```
/**
 * for the page proofer feedback.
 */

function pageProofer(d, t) {
	var url = "";

	if (GLYGEN_ENV === "beta") 
		url = "//app.pageproofer.com/overlay/js/3502/1801";

	if (GLYGEN_ENV === "test")
		url = "//app.pageproofer.com/overlay/js/3487/1801";

	if (GLYGEN_ENV === "beta" || GLYGEN_ENV === "test") {
		var pp = d.createElement(t),
			s = d.getElementsByTagName(t)[0];
		pp.src = url;
		pp.type = "text/javascript";
		pp.async = true;
		s.parentNode.insertBefore(pp, s);
	}
}
```

```
pageProofer(document, "script");
```


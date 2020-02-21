Most of the time you'll be working with these files: 
* Router - /app/public/index.php 
It contains all URL mapping rules and defines what controller methods are applied for each of the rules. Usually one rule corresponds to one type of website pages. Also each rule triggers one controller method 
 

`
// item page
Router::route('/([0-9]+)/([^/]+)', function($id, $artist_name) use($controller){

	$controller -> itemPage($id, $artist_name);

});
`

* Controller - /app/src/controller.php
Contains list of me
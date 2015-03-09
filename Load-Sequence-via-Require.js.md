In the [Add Sequence](https://github.com/IanLunn/Sequence/wiki/Documentation#add-sequence) section of the [documentation](https://github.com/IanLunn/Sequence/wiki/Documentation), we describe how to add Sequence and its dependencies to a page the traditional way. If you'd rather, Sequence can be loaded via [RequireJS](http://requirejs.org/).

The following is an example of loading Sequence via RequireJS and can be found in `tests/themes/amd`.

Add Require.js and a reference to your application to the HTML:

```html
<script src="scripts/require.js" data-main="scripts/app"></script>
```

In `app.js`, add the following:

```javascript
require.config({
  baseUrl: 'scripts',
  paths: {
    imagesLoaded: 'imagesloaded.pkgd.min',
    Hammer: 'hammer.min'
  }
});

require(["sequence"], function(sequence) {

  var element = document.getElementById("sequence");
  
  var options = {
    autoPlay: true
  };

  var mySequence = sequence(element, options);
});
```

In `config.paths` we've pointed requireJS to Sequence's dependencies, imagesLoaded and Hammer. Within the `require()` function we then initiate Sequence and set its options as per the remainder of the [Add Sequence](https://github.com/IanLunn/Sequence/wiki/Documentation#add-sequence) documentation.
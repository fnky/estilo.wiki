> TODO

- Abstract Syntax Tree
- Writing a parser
- Streaming

```js
var css = require('css');
var through = require('through2');

function cssStream(content, options) {
  var stream = through();
  var ast = css.parse(content, options);
  stream.write(ast);
  return stream;
}

module.exports = function (options) {
  return through.obj(function (file, enc, callback) {
    if (file.isNull() || file.isDirectory()) {
      this.push(file);
      return callback();
    }

    if (file.isStream()) {
      this.emit('error', new Error('Streams not supported.'));
      return callback();
    }

    if (file.isBuffer()) {
      var ast = css.parse(file.contents.toString(), options);

      file.contents = ast;

      this.push(file);
      return callback();
    }
  });
};
```

> Above example isn't tested, only an idea.
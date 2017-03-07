```html
<!DOCTYPE html>
<html>

<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width">
    <script src='./dist/jsx-parser.js'></script>
    <script src='./dist/evalJSX.js'></script>
    <script src='./dist/anu.js'></script>
    <script>
        var React = window.anu
        evalJSX.globalNs = 'React';
        var Counter = React.createClass({
            getInitialState: function() {
                // naming it initialX clearly indicates that the only purpose
                // of the passed down prop is to initialize something internally
                return {
                    count: this.props.initialCount
                };
            },

            handleClick: function() {
                this.setState({
                    count: this.state.count + 1
                });
            },

            render: function() {
                return evalJSX(`<div onClick={this.handleClick.bind(this)}>{this.state.count}</div>`, {
                    this: this
                });
            }
        });
        window.onload = function() {
            React.render(evalJSX('<Counter initialCount={7}/>', {
                Counter: Counter
            }), document.body);
        }
    </script>
</head>

<body>
    <div>这个默认会被清掉</div>
</body>

</html>
```
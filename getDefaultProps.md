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
        var Parent = anu.createClass({
            displayName: 'Parent',
            getDefaultProps() {
                return {
                    name: 'world'
                }
            },
            render() {
                return evalJSX('<HelloComponent {...{name:this.props.name}} />', {
                    HelloComponent: HelloComponent,
                    this: this
                })
            }
        })

        function HelloComponent(props, context) {
            return evalJSX(`<div>Hello {props.name}</div>`, {
                this: this,
                props: props
            })
        }

        window.onload = function() {
            anu.render(Parent, document.body)
        }
    </script>
</head>

<body>

    <div>这个默认会被清掉</div>
</body>

</html>
```

或者

```
 class Parent extends anu.Component {
            getDefaultProps() {
                return {
                    name: 'world'
                }
            }
            render() {
                return evalJSX('<HelloComponent {...{name:this.props.name}} />', {
                    HelloComponent: HelloComponent,
                    this: this
                })
            }
        }

        function HelloComponent(props, context) {
            return evalJSX(`<div>Hello {props.name}</div>`, {
                this: this,
                props: props
            })
        }

        window.onload = function() {
            anu.render(Parent, document.body)
        }
```
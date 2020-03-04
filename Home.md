
## Problem:

```javascript
import React from 'react'

class SomeListComponent extends React.Component {
  constructor (props) {
    this.state = { items: props.items }
  }

  shouldComponentUpdate (nextProps) {
    return nextProps.items !== this.props.items
  }

  handleClick (index) {
    this.props.onClick(index)
  }

  renderElement (item, index) {
    return <li onClick={() => this.handleClick(index)}>{item.text}</li>
  }

  render () {
    return (
      <ul style={{ backgroundColor: 'red', height: 100 }}>
        {this.state.items.map((item, i) => this.renderElement(item, i))}
      </ul>
    )
  }
}

export default SomeListComponent
```

## Issues:
* Constructor don't have super(prop);
* Used state and which is initialize in constroctor so it will never update on prop change.
* In shouldComponentUpdate it is required to traverse object for comparision otherwise both object never be identical. So it is better to handle via virtual dom if there are no heavy opration
* If we don't use any react life cycle then it is better to use functional component

## Solution:

```javascript
const SomeListComponent = ({ items, onClick }) => (
  <ul style={{ backgroundColor: 'red', height: 100 }}>
    {items.map((item, index) => (
      <li onClick={() => onClick(index)}>{item.text}</li>
    ))}
  </ul>
);
```

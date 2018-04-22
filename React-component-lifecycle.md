* `constructor`
  * Called when the component's object is created, before mounting.
  * Used to
    * Initialise `state`.
      * If the `state` depends on the `props`, then the `state` probably needs to be updated when the parent changes the `props`. This is done by implementing the static method [`getDerivedStateFromProps`](https://reactjs.org/docs/react-component.html#static-getderivedstatefromprops).
    * Bind any handler to the `this`instance (`this.someHandler = this.someHandler.bind(this)`).

* `static getDerivedStateFromProps(nextProps, prevState)`
  * Called after the instance is constructed and also after new `props` are passed in.
  * Should return an object to update `state` or return `null` if no `state` updated is needed.
  * Needs to be implemented if the state needs to be updated on a state change.

* `render`
  * Typically used to return the element tree for this component's instance, computed based on the `state` and `props`. See the [`render` documentation](https://reactjs.org/docs/react-component.html#render) for details.

* `componentDidMount`
  * Called after the instance is mounted and and rendered.
  * Should be used to start asynchronous tasks, such as network requests or scheduled actions.

* `shouldComponentUpdate(nextProps, nextState)`
  * Used to determine if a new update is needed due to the new `props` and `state` values.
  * Defaults to `true`.
  * Should be implemented if `props` and `state` changes do not always imply a new `render`.

* `componentDidUpdate(oldProps, oldState)`
  * Called after the instance was updated.
  * Can be used to start asynchronous tasks, such as network requests or scheduled actions.

* `componentWillUnmount`
  * Called before the component is unmounted.
  * Should be used to terminate any pending asynchronous actions`.

![React lifecycle - credits to D. Abramov](https://raw.githubusercontent.com/isel-leic-daw/1718v-public/master/imgs/react-lifecycle-dan-abramov.jpg)
  
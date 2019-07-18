
[Demo TODO application](http://github.com/fletcher91/link-redux-todo)

Link provides the functionality to build a fully-featured linked-data browser, it's also possible to just mix-and-match the functionality you need for your specific application.

Most tasks (e.g. data fetching) can be done in a number of ways, each with their own considerations. Link generally provides both imperative and declarative ways to attain the desired result. The imperative tools usually provide quick and easy results with a lot of flexibility, while the declarative tools provide a stable base for scaling and adapting to a variety of data sources.

Most applications will use both to achieve the best balance between performance, readability, scalability and maintainability.

Note: Link-redux has been through a lot of changes since its inception, the name implies the use of the popular Redux framework, while this was true in the past, link-redux has dropped its dependency and provides it's own middleware which is better adopted for processing linked data.

# Preparations
Use `createStore` to initialize a store to hold all data, and pass it to the `RenderStoreProvider` to provide your child components access;

```jsx
const lrs = createStore()

ReactDOM.render(
  (
    <RenderStoreProvider value={lrs}>
      // The rest of your app
    </RenderStoreProvider>
  )
  document.getElementById('app')
)
```

## IRI's
Linked data uses [URL's](https://simple.wikipedia.org/wiki/Uniform_Resource_Locator) for resources and properties. It can be tedious to write and instantiate those URL's, so the store provides a helper with [some namespaces](https://github.com/fletcher91/link-lib/blob/master/src/utilities/constants.ts#L388) for that.

```javascript
const lrs = createStore()
export const NS = lrs.namespaces
```

Use `NS.app('my/path')` for all app-related things and when you're not sure. It is always relative to [the domain](https://developer.mozilla.org/en-US/docs/Web/API/HTMLHyperlinkElementUtils/origin) your app is viewed on (github.com in the case of this documentation).
```javascript
// The `app` namespace is relative, it uses window.location.origin (the current location)
NS.app('fletcher91/link-lib') // https://github.com/fletcher91/link-lib
```
A lot of popular namespaces are preconfigured ([see the list](https://github.com/fletcher91/link-lib/blob/master/src/utilities/constants.ts#L388)) 
```javascript
NS.foaf('name')
NS.owl('sameAs')
```

The following popular ontologies are available as plain objects as well;
* [ActivityStreams 2.0](https://www.w3.org/TR/activitystreams-core/)
* [DCTerms](http://www.dublincore.org/specifications/dublin-core/dcmi-terms/)
* [RDF](https://www.w3.org/TR/rdf11-primer/)
* [RDF Schema](https://www.w3.org/TR/rdf-schema/)
* [Schema.org](https://schema.org)
* [SHACL](https://www.w3.org/TR/shacl/)
* [XSD](https://www.w3.org/TR/xmlschema11-1/)

Which can be called more easily;
```javascript
NS.schema.name
NS.rdf.type
```

# Accessing the store
Retrieve the store in your component;
### Hooks
#### [useLRS](https://fletcher91.github.io/link-redux/globals.html#uselrs)
```jsx
const MyComponent = () => {
  const lrs = useLRS()
}
```
### HOC
#### [withLRS](https://fletcher91.github.io/link-redux/globals.html#withlrs)
```jsx
const MyComponent = (props) => {
  const lrs = props.lrs
}

const EnhancedComponent = withLRS(MyComponent)
```

# Retrieving server data
### Declarative
Mounting a `LinkedResourceContainer` will retrieve the resource passed as `subject` when it's not in the store yet.

```jsx
<LinkedResourceContainer subject={NS.app('person/5')} />
```

### Store
#### [LRS.getEntity](https://fletcher91.github.io/link-lib/classes/linkedrenderstore.html#getentity)
The simplest method to fetch data from a server is via `getEntity`, which returns a promise which will resolve once the resource has been fetched. The promise has no value, rather your component should re-render when it finishes loading.
```javascript
await lrs.getEntity(NS.app('person/5'))
```
#### [LRS.queueEntity](https://fletcher91.github.io/link-lib/classes/linkedrenderstore.html#queueentity)
Use `queueEntity` to let the store know it should be fetched in the near future. It is considerably more performant than `getEntity` since it doesn't create a promise and allows the store to batch data requests more efficiently.
```javascript
lrs.queueEnitity(NS.app('person/5'))
```
# Querying data
### Hooks
Not available at the time of writing

### HOC
#### [link](https://fletcher91.github.io/link-redux/globals.html#link)
```javascript
const MyComponent = (props) => {
  return (
    <div>
      <h1>{props.name.value}</h1>
      <p>{props.description.value}</p>
    </div>
  )
}

const EnhancedComponent = link([NS.schema.name, NS.schema.description])(MyComponent)
```

### Store
#### [LRS.tryEntity](https://fletcher91.github.io/link-lib/classes/linkedrenderstore.html#tryentity)
Use `tryEntity` to retrieve actual data from the store. An empty array is returned when no data was found.

```javascript
const data = lrs.tryEntity(NS.app('person/5'))
```

# Rendering resources


# Rendering properties


# Rendering data types


# Actions, middleware and state changes


# Inheritance and reasoning


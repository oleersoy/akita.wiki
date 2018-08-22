Possible Refactoring

### Moving Queries Into Stores?

#### Current

Currently we inject the store into the query and then build query methods on the query like this:

```
@Injectable({
  providedIn: 'root'
})
export class ProductsQuery extends QueryEntity<State, Product> {
  constructor(protected store: ProductsStore) {
    super(store);
  }

  getProducts(value: string) {
    return this.selectAll({
      filterBy: entity => entity.title.toLowerCase().includes(value)
    });
  }
}
```

#### Future

```
let products:Array<Product> = productStore.filter((entity)=>entity.title.toLowerCase().includes(value));
```

### ID Type
Akita has an `ID` Type for IDs.  Is this needed? Could Akita just rely on anything that is unique and has `id` as the key by default, and then allow the `id` key to be configurable, but be any type that is globally unique for all instances?

# Tasks

## Update subscribe method arguments [within the second tutorial](https://engineering.datorama.com/building-a-shopping-cart-in-angular-using-akita-c41f6a6f7255)?

The method:
```
this.productsService.get().subscribe();
```
## Redux

### Accessing Redux change history?

### Turning off Redux change history?

## State

### Mixing General and Entity State

It looks like we can keep both general and entity state in a store?  For example the todo app does this:

```
const initialState = {
  ui: { filter: VISIBILITY_FILTER.SHOW_ALL }
};

@Injectable({
  providedIn: 'root'
})
@StoreConfig({ name: 'todos' })
export class TodosStore extends EntityStore<State, Todo> {
  constructor() {
    super(initialState);
  }
}

```

I found this a bit confusing at first ... wondering if it's better to separate the two?  Might lead to cleaner code and better readability and make it easier to grasp Akita ...

The reason I found it confusing is that Entity stores are explained as being stores for entities ... OK simple enough ... and then we go ahead and push unstructured data into it ... wait a minute what going on ...?


## State Interfaces

These seem somewhat redundant.  For example we already have a `Todo` interface for a todo type.  So why define yet another interface like this:

```
export interface TodoState extends EntityState<Todo> {
  ui: {
    filter: VISIBILITY_FILTER
  };
}
```

## Optimistic User Interface

Support assigning IDs to a graph of entities initially and updating the graph in the event that the instances come back from the backend persistance service with a new ID.
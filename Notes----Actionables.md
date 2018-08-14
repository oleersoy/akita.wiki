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

## What does Redux do?

So I was wondering why Redux needs actions and Reducers and I asked about it here:

https://stackoverflow.com/questions/51830554/why-does-redux-need-actions-and-reducers

Looks like there's a lot of confusion with respect to mapping and filtering and undo / redo functionality.  I think Eclispe EMF command patterns might be a better fit in general now that we have Typescript.


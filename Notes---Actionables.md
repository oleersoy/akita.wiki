## Moving Queries Into Stores?

### Current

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

### Future

```
let products:Array<Product> = productStore.filter((entity)=>entity.title.toLowerCase().includes(value));
```



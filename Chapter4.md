# Chapter 4 - connecting to an actual backend

So far so good. We have a server, we have a schema, we have webpack to build everything. However, this doesn't mean much - our data is still inline and our schema is the simplest possible. Let's connect the server to a real backed like a Magento cloud instance (tadaaah!).

What does this mean for us? Instead of having our resolvers return our dummy data, we'll have them query the Magento instance and return real data. For the sake of simplicity we'll also update our schema to use the same schema as Magento.

## What to query?

The easiest query to perform is the search query, since it's already used by the PWA (so we'll shamelessly copy and paste this in our project). We'll write a resolver function which will take the search term as an argument

## Querying the backend - GraphQL edition

### Implementing the datasource

Well, we have to use a datasource. Luckily, I found [this handy datasource implementation](https://github.com/poetic/apollo-datasource-graphql) which allows the Apollo Server to connect to a GraphQL datasource (the server comes only with a REST datasource implementation). Here's the (naive) API implementation:

```javascript
class MagentoGraphqlApi extends GraphQLDataSource {
    constructor() {
        super();
        this.baseURL = process.env.MAGENTO_GRAPHQL_URL;
    }

    async searchProducts(inputText) {
        try {
            const response = await this.query(productSearch, {
                variables: {
                    inputText
                }
            });
            return response.data.products;
        } catch (e) {
            console.log(`ERROR`);
            console.log(e);
        }
    }
}
```

### Adding a resolver

The resolver is straightforward - we need to take the search argument as parameter, perform the query and then map the result to our custom schema:

```javascript
products: async (parent, args, {dataSources}, info) => {
        const searchTerm = args.searchTerm;
        const {items} = await dataSources.magentoGraphqlApi.searchProducts(
            searchTerm
        );

        const products = items.map(item => {
            return {
                name: item.name,
                sku: item.sku
            };
        });

        return products;
    },
```

## Querying the backend - REST edition

For the REST part of the backend there's only one choice - guest carts (since this is the only resource that we can access anonymously). As usual, we start with the datasource:

### Implementing the datasource

Apollo Server comes with a `RESTDataSource` implementation that you can extend, so our datasource is simple (for now):

```javascript
class MagentoRestApi extends RESTDataSource {
    constructor({url}) {
        super();
        this.baseURL = url;
    }

    async createCart() {
        return this.post(`guest-carts`);
    }

    async getCart(cartId) {
        return this.get(`guest-carts/${cartId}`);
    }
}
```

### Implementing the resolver

The resolver is straightforward - we just need to map the JSON result to our schema.

```javascript
createCart: async (parent, args, {dataSources}, info) => {
    const cartQuote = await dataSources.magentoRestApi.createCart();
    const cart = await dataSources.magentoRestApi.getCart(cartQuote);

    return {
        id: cart.id,
        quote: cartQuote,
        items: cart.items,
        currency: cart.currency.global_currency_code
    };
};
```

## Make the datasources to the Apollo Server constructor

We can pass the datasources to the Apollo Server so that they can be consumed in our resolvers:

```javascript
const server = new ApolloServer({
    typeDefs,
    resolvers: {Query, Mutation},
    dataSources: () => {
        return {
            magentoGraphqlApi: new MagentoGraphqlApi({
                url: process.env.MAGENTO_GRAPHQL_URL
            }),
            magentoRestApi: new MagentoRestApi({
                url: process.env.MAGENTO_REST_URL
            })
        };
    }
});
```

Restart the server, reload the playground and here it is. Our first real query:

```graphql
query products($searchTerm: String) {
    products(searchTerm: $searchTerm) {
        name
        sku
    }
}
```

Make sure you enter your `searchTerm` in the "variables" section.

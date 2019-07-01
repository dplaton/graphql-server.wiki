# Chapter 1 - First steps

My approach is usually "baby-steps", so I started by creating a basic Apollo Server having only [the docs](https://www.apollographql.com/docs/apollo-server/getting-started/) as my guide. In a couple minutes (more like... 10 minutes) I had a GraphQL server running with dummy data and one resolver to access it.

The next step is to externalize the schema, that is to load it from a file instead of the nice templates string. So how do we get from

```javascript
const typeDefs = gql`
    type Book {
        title: String!
        author: String!
    }

    type Query {
        books: [Book]
    }
`;
```

to just `import typeDefs from './schema.graphql'`. Turns out it's not that easy. One does not simply import a graphql file, since it's just text. Wouldn't it be great if we had some sort of... compiling going on? And while we're at it - some sort of build system that bundles all of this together into one nice javascript file? Yep, here comes [Webpack](https://webpack.js.org/).

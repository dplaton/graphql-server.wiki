# Chapter 3 - load the schema from an external file

Loading the schema from an external file it's surprisingly easy: you just have to add a loader to your webpack config file so that webpack can load the graphql files:

```javascript
{
    test: /\.(graphql|gql)$/,
    exclude: /node_modules/,
    loader: 'graphql-tag/loader'
};
```

Then you can import your schema using `import typeDefs from './schema.graphql' and Bob's your uncle!

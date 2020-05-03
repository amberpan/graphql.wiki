Both Query and Mutation need to have resolvers to process the request and prepare response. 
* Query Resolver should implement `GraphQLQueryResolver` interface. Refer [QueryResolver](https://github.com/amberpan/graphql/blob/master/src/main/java/com/sample/graphql/query/Query.java).
* Mutation Resolver should implement `GraphQLMutationResolver` interface. Refer [MutationResolver](https://github.com/amberpan/graphql/blob/master/src/main/java/com/sample/graphql/mutation/Mutation.java).

The beans should be available in spring context. The methods you define in these resolvers should match the signature as defined in schema file.

To resolve complex types in GraphQL, classes should implement `GraphQLResolver` interface. Refer [AddressResolver](https://github.com/amberpan/graphql/blob/master/src/main/java/com/sample/graphql/query/AddressResolver.java).


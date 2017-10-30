## Day 1

- Redux creates a container that holds the dispatcher-store, reducers, state, etc.
- User clicks, dispatches two actions
  - One to display a spinner
  - One to go to the rest service to request data

- GraphQL: An API wrapper for your data
  - A query language to access fragments of the data graph
  - Over/underfetching problem.
  - If your database is the public library, *then GraphQL would be the librarian*.

- Relay
  -  Figures out which components are going to render and will get the query fragments for them. It will compile these into a single query — a consolidated list of properties that it needs from the server
  - Manages store, make AJAX calls to the GraphQL server to get the data, colocates queries, has a validation system against the GraphQL schema
  - Optimistic updates

- Problems w/ React components
  - What data do we need?
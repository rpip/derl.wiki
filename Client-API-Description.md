This is a list of API functions that we need to add to build a complete client.

### Helper API
 * DeleteEdges(mu, uid, predicates)

### Client API
 * client.Login(userid, password)
 * client.Alter(op)
 * client.NewReadOnlyTxn()
 * client.NewTxn()

### Transactions API
 * txn.Query(query)
 * txn.QueryWithVars(query, vars)
 * txn.Mutate(mutation)
 * txn.Commit()
 * txn.Discard()

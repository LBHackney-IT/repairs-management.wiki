Find a work order
```
MATCH (n:`Graph::WorkOrder`) WHERE n.reference = 'WORK_ORDER_REF' RETURN n
```

Work orders with other related orders
```
MATCH p=(n)-[*3..9 {extra: false}]-()
WHERE n.reference > 'A_RECENT_WORK_ORDER_REF' AND n.reference < 'A'
RETURN p
```

Related work orders
```
MATCH p=(n {reference: 'WORK_ORDER_REF'})-[*..9 {extra: false}]-() RETURN p
```

Incremental delete (neo4j is unhappy when deleting > 60k nodes)
```
MATCH (n:`Graph::ModelName`)
WHERE n.reference > '01500000'
WITH n
LIMIT 50000
DETACH DELETE n
```

Last Note
```
MATCH (n:`Graph::Note`)
RETURN n
ORDER BY n.note_id DESC
LIMIT 1
```
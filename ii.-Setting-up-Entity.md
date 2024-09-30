## 1. Entity Setup
Setting up an entity includes the following. 
* Define the `entity` to be fetched using `DataProvider` - which is basically a class with entire object graph (with nested typed properties).
* Define the `entity schema` which is schema path mapping of the entire entity object graph. Each mapping consists of a `query` and `transformer` pair mapped to a sections of object graph (using XPaths or JsonPath for schema paths)

### 1.1 Entity
To mark the class as Entity, implement the class from `IEntity` interface.
Bear in mind this is the root entity to be fetched.

>Below is an example `Customer` entity.
>
> ```
> public class Customer : IEntity
>    {
>        public int CustomerId { get; set; }
>        public string CustomerCode { get; set; }
>        public string CustomerName { get; set; }
>        public Communication Communication { get; set; }
>        public Order[] Orders { get; set; }
>    }
> ```

For the customer class, we can see there are three levels of nesting in the object graph.
- Level 1 with paths: `Customer`
- Level 2 with paths: `Customer.Communication` and `Customer.Orders`
- Level 3 with paths: `Customer.Orders.Items`

If we choose XML Schema Definition (XSD) for the object schema of the above Customer class fo mapping with XPATHs
then below is the Customer XSD and XPaths for different nesting levels.

> Schema mappings using XPaths are
> ```
> - Level 1 with XPath: Customer
> - Level 2 with XPaths: Customer/Communication and Customer/Orders
> - Level 3 with XPath: Customer/Orders/Order/Items/Item

### 1.2 Entity Schema Definition
Define entity schema definition for the entity in context.

* `Entity schema definition` is basically a configuration with hierarchy of `query/transformer` pairs mapped to the schema paths pointing to different levels of the entity's object graph.
* `Query` is an implementation to fetch data for a certain section of object graph from an underlying data storage. 
* `Transformer` is an implementation to map the data fetched by the linked query to the relevant sections of the entity's object graph.

To define Entity schema, implement `BaseEntitySchema<T>` interface where T is entity in context.

>
Example Entity Schema Definition (using XPaths)
> The `Customer` entity with `three` levels of `nesting` is configured below in `CustomerSchema` definition to show `query/transformer` pairs nested accordingly mapping to object graph using the XPath definitions.
>
> ```
> internal class CustomerSchema : BaseEntitySchema<Customer>
>    {
>       public override IEnumerable<Mapping<Customer, IQueryResult>> GetSchema()
>       {
>           return CreateSchema.For<Customer>()
>               .Map<CustomerQuery, CustomerTransform>(For.Paths("customer"),
>                customer => customer.Dependents
>                   .Map<CustomerCommunicationQuery, CustomerCommunicationTransform>(For.Paths("customer/communication"))
>                   .Map<CustomerOrdersQuery, CustomerOrdersTransform>(For.Paths("customer/orders"),
>                       customerOrders => customerOrders.Dependents
>                           .Map<CustomerOrderItemsQuery, CustomerOrderItemsTransform>(For.Paths("customer/orders/order/items")))
>               ).Create();
>       }
>   }
>```

## 2. Query/Transformer
### 2.1 Query/Transformer Mapping
Every `Query` type in the `EntitySchema` definition should have a complementing `Transformer` type.
You could map multiple `schema paths` to a given query/transformer pair. Currently, `XPath` and `JSONPath` schema languages are supported.

>Below is the snippet from `CustomerSchema` definition.
>```
>   .Map<CustomerQuery, CustomerTransform>(For.Paths("customer", "customer/code", "customer/name"))
>```

### 2.2 Nested Query/Transformer Mappings
* You could nest query/transformer pairs in a `parent/child` hierarchy. In which case the output of the parent query will serve as the input to the child query to resolve its query paramter.
* The query/transformer mappings can be `nested` to `5` levels down.
* When certain `schema paths` are included in the DataProvider `request` to fetch the Entity, the relevant query and transformer pairs get executed in the order of their nesting to hydrate the entity. 

>Example nesting of Communication query under Customer query. 
>```
>     .Map<CustomerQuery, CustomerTransform>(For.Paths("customer"), -- Parent
>           customer => customer.Dependents
>               .Map<CustomerCommunicationQuery, CustomerCommunicationTransform>(For.Paths("customer/communication")) -- Child
>```

Please see the execution sequence below for queries and transformers nested in CustomerSchema implemented above.

<img width="1202" alt="image" src="https://github.com/CodeShayk/Schemio/blob/master/Images/EntitySchemaDefinition.png">


`Please Note:` If you need to support custom schema language for mapping the object graph, then see extending schemio section below.

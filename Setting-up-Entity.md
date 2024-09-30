### Step 1. Entity Setup
Setting up an entity includes the following. 
* Define the `entity` to be fetched using `DataProvider` - which is basically a class with entire object graph (with nested typed properties).
* Define the `entity schema` which is schema path mapping of the entire entity object graph. Each mapping consists of a `query` and `transformer` pair mapped to a sections of object graph (using XPaths or JsonPath for schema paths)

#### 1.1 Entity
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
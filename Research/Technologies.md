# Technologies Considered

## Database systems

  - [Neo4j](http://neo4j.com/)
      + Used in production by large companies (Ebay, Wallmart...)
      + Very flexible
      + No ACID transactions (database is not 100% reliable)
      + GPL License (might stand in the way of open-sourcing the product)
      + No clear pricing, and no clustering in the free version (divide the database on several PCs when it's too big)
  - [OrientDb](http://www.orientechnologies.com/orientdb/)
      + Reliable and stable
      + Has ACID transactions (very few noSQL databases have that)
      + Apache licensing (Open-source friendly license)
      + Has classical relational features
      + Free version has all we need
  - [PostgreSQL](http://www.postgresql.org/)
      + Relational + document database
      + Has ACID transactions
      + Very liberal license 
      + Completely free

--------

## Frameworks

### [Collective Access](http://www.collectiveaccess.org)
CollectiveAccess is free open-source software for managing and publishing museum and archival collections.

 - (+) Allows any sort of collection, adding fields is "easy"
 - (+) Runs on standard technology (PHP/MySQL)
 - (+) Complete solution, ready to work out of the box
 - (-) No easy export-import path from the current FAI database to CA
 - (-) Website is read-only (no user participation) and likely monolithic; customization is probably difficult
 - (-) User interface (archivists-facing interface) is complex and confusing
 - (-) Underused; User pool is small, as are examples and test cases. If help is needed, it will likely come in the form of paid consulting or development.

### [Drupal](http://www.drupal.org)
Drupal is an open source content management platform powering millions of websites and applications. It is built, used, and supported by an active and diverse community of people around the world.

 - (+) Allows any sort of object type. Adding fields is easy
 - (+) Runs on standard technology (PHP/Any database)
 - (+) A lot of tools are ready-made, and a lot of community-developed plugins exist to add almost any functionality one can think of
 - (+) Widely, widely used. Easy to find examples and use cases, easy to find advice. Easy also to hire someone to make changes later. Paid consulting is also available.
 - (-) A non-negligible effort has to be made to tie the different modules together so they can work as a coherent whole
 - (-) A stack of related technologies have to be installed on top of Drupal to keep a reliable performance, so server processing power/storage space has to be slightly above average
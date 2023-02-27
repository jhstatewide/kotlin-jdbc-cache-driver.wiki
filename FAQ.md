# FAQ - kotlin-jdbc-cache-driver

## What is kotlin-jdbc-cache-driver?

Kotlin-jdbc-cache-driver is a caching tool designed to cache the result of SQL queries, specifically the ResultSet, either in memory or files. It acts as a JDBC driver that acts as a wrapper over any third-party JDBC driver.

## What is the purpose of caching SQL queries?

Caching SQL queries allows subsequent requests for the same query to be served directly from the cache without the need for repeated database queries, resulting in improved performance and reduced load on the database.

## How can kotlin-jdbc-cache-driver improve performance of database-driven applications?

By leveraging kotlin-jdbc-cache-driver, developers can improve the performance and efficiency of their database-driven applications. Caching SQL queries reduces the need for repeated database queries, which can significantly improve application performance.

## What is the syntax of the URL for kotlin-jdbc-cache-driver?

The syntax of the URL can be:

jdbc:cache:file:{path-to-the-cache-directory} for on disk cache
jdbc:cache:mem:{name-of-the-cache} for in memory cache
What properties do I need to provide to initialize kotlin-jdbc-cache-driver?

To build a connection you have to provide the URL and some properties. The properties that are passed to both the cache driver and the backend driver include:

cache.driver.url contains the typical JDBC URL of the backend driver.
cache.driver.class contains the class name of the backend driver.
Can I use any compliant JDBC driver with kotlin-jdbc-cache-driver?

Yes, you can use any compliant JDBC driver as the backend driver for kotlin-jdbc-cache-driver.

## How can I disable caching?

You can disable the cache by setting false to the property cache.driver.active. In this mode, the cache driver is transparent, and all the queries and results are handled by the backend-driver.

## What are the future plans for kotlin-jdbc-cache-driver?

In addition to its existing features, kotlin-jdbc-cache-driver plans to add more customization options, including the ability to set a Time-To-Live (TTL) value for cached data. It is also exploring support for standard "JSR-107" caching, which is a widely-used caching standard in the Java ecosystem.
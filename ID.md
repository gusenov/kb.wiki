- [8 versions of UUID and when to use them](https://www.ntietz.com/blog/til-uses-for-the-different-uuid-versions/)

# Wikipedia

- [Category:Identifiers](https://en.wikipedia.org/wiki/Category:Identifiers)
- [Descriptor](https://en.wikipedia.org/wiki/Descriptor)
- [Handle (computing)](https://en.wikipedia.org/wiki/Handle_(computing))
- [Handle System](https://en.wikipedia.org/wiki/Handle_System)
- [Identity correlation](https://en.wikipedia.org/wiki/Identity_correlation)
- [Category:Unique identifiers](https://en.wikipedia.org/wiki/Category:Unique_identifiers)  *represent various schemes used to uniquely reference people, companies, and other things across domains, systems and organizations.*
- [Unique identifier](https://en.wikipedia.org/wiki/Unique_identifier)  *is an identifier that is guaranteed to be unique among all identifiers used for those objects and for a specific purpose.*
- [Universally unique identifier](https://en.wikipedia.org/wiki/Universally_unique_identifier)  *is a 128-bit label used for information in computer systems.*
- [Snowflake ID](https://en.wikipedia.org/wiki/Snowflake_ID)  *are a form of unique identifier used in distributed computing.*
- [Object identifier (OID)](https://en.wikipedia.org/wiki/Object_identifier)  *for naming any object, concept, or "thing" with a globally unambiguous persistent name.*
- [Digital object identifier (DOI)](https://en.wikipedia.org/wiki/Digital_object_identifier)  *is a persistent identifier or handle used to uniquely identify various objects*
- [Uniform Resource Identifier (URI)](https://en.wikipedia.org/wiki/Uniform_Resource_Identifier)  *is a unique sequence of characters that identifies a logical or physical resource used by web technologies.*
- [Uniform Resource Name (URN)](https://en.wikipedia.org/wiki/Uniform_Resource_Name)  *is a Uniform Resource Identifier (URI) that uses the urn scheme.*
- [Discriminator](https://en.wikipedia.org/wiki/Discriminator)  *is a field of characters designed to separate a certain element from others of the same identifier.*

# Correlation ID (Transit ID)

- [Rapid7 Blog / The Value of Correlation IDs](https://www.rapid7.com/blog/post/2016/12/23/the-value-of-correlation-ids/)
   - *today one request to a particular domain can involve a myriad of subsequent asynchronous requests from the starting domain to others.*
   - *For example, you send a request to Expedia, but behind the scenes Expedia is forwarding your request as a message to a message broker. Then that message is consumed by a hotel, airline and car rental agency that responds asynchronously too. So the question comes up, with your one request being passed about to a multitude of processing consumers, how do we keep track of the transaction? The answer is: use a Correlation ID.*
- [Okta / Correlation ID: Definition, Functionality and Uses](https://www.okta.com/identity-101/correlation-id/)
   - *Correlation IDs bundle one transaction as it moves through multiple processors.*
   - *You run an auction website that provides items from hundreds of sellers. Your visitor buys from three sellers in one order. Your website splits those orders to the disparate sellers. A week later, your client asks where the order is. A correlation ID could help you track all of the pieces that make up this one order.*
   - *if your workflows include sub-processors, assigning these unique numbers could help you provide optimal customer service.*
- [Correlation ID](https://enginyoyen.com/correlation-id/) by *Engin Yöyen*
   - *A Correlation ID refers to an ID that uniquely links discrete events together across different services, which has a single origin.*
   - *For instance, a single user action, such as ordering an item, could generate multiple service calls.*
   - *A common approach to makes use of correlation IDs is to log the transaction in each service, collect logs, and transfer to a centralised logging solution.*
- [Correlation IDs for microservices architectures](https://hilton.org.uk/blog/microservices-correlation-id) by *Peter Hilton*
   - *Any system that processes more than one ‘order’ at a time will end up with system logs that interleave log messages for multiple orders.*
   - *A correlation ID uniquely identifies each ‘customer order’, or the equivalent in your system.*
   - *Once you have a correlation ID, you include it in every log message and network request, such as HTTP requests to microservices.*

# UUID

- [What if your UUIDs could be both globally unique, yet sortable? Say hello to UUID v7.](https://www.linkedin.com/posts/michael-drogalis_what-if-your-uuids-could-be-both-globally-activity-7345821008420904960-g3ST/)

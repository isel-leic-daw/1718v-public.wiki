# Calendar #

## Important dates ##

* Project phase 1 delivery: 7 April
* Project phase 2 delivery: ~~19 May~~ 26 May
* Project phase 3 delivery: ~~9 June~~ 23 June.

## Weeks ##

* W1 - 19/2
    * Course introduction; Web APIs; revisit the architecture of the Web.
    * [Introduction to Web APIs](Web-APIs)
    
* W2 - 26/2
  * Revisit the HTTP protocol; how to fail; representation design.
  * [HTTP method selection](HTTP-method-selection)
  * [Focus on the representation semantics, leave the transfer semantics to HTTP](https://blog.pedrofelix.org/2016/08/22/focus-on-the-representation-semantics-leave-the-transfer-semantics-to-http/)
  * [How to fail in HTTP APIs](How-to-fail-in-HTTP-APIs)

* W3 - 5/3
  * Plan: IoC and DI, DI containers, Spring, Spring MVC, Spring Boot, Spring WebFlux.
  * [Spring IoC and DI container](https://docs.spring.io/spring/docs/current/spring-framework-reference/core.html#beans). Skip over the XML configuration metadata, since we will not be using it. Focus on the Java based configuration, including annotations:
    * [Configuration classes and factory methods](https://docs.spring.io/spring/docs/current/spring-framework-reference/core.html#beans-java).
    * [Annotation based configuration](https://docs.spring.io/spring/docs/current/spring-framework-reference/core.html#beans-annotation-config).
    * [Classpath scanning](https://docs.spring.io/spring/docs/current/spring-framework-reference/core.html#beans-classpath-scanning).
  * [Spring Web MVC](https://docs.spring.io/spring/docs/current/spring-framework-reference/web.html)
    * Focus on the architectural elements, namely controllers and pipeline. The configuration will be done differently because we will be using [Spring Boot](https://docs.spring.io/spring-boot/docs/current/reference/htmlsingle/#boot-features-developing-web-applications).
  * [Spring Web Flux](https://docs.spring.io/spring/docs/current/spring-framework-reference/web-reactive.html).
  * [Spring Boot](https://docs.spring.io/spring-boot/docs/current/reference/htmlsingle/).
  * [Spring Initializr](https://start.spring.io).
  * [Project phase 1 requirements](https://github.com/isel-leic-daw/1718v-public/wiki/project-phase1).
  * [Spring Boot examples](https://github.com/isel-leic-daw/1718v-public/tree/master/samples).
  * [Spring Boot demos made during the classes](https://github.com/isel-leic-daw/1718v-public/tree/master/demos).
    * The projects with the "pl" identifier were done on the "night" classes.

* W4 - 12/3
  * Continue with Spring MVC.
    * [Exception handling](https://docs.spring.io/spring/docs/current/spring-framework-reference/web.html#mvc-exceptionhandlers)
  * Representation design, hypermedia, web linking, HAL, Siren, Collection+Json, JSON Home.
  * [HAL-Hypermedia Application Language](https://tools.ietf.org/html/draft-kelly-json-hal-08).
    * Example: [Amazon API Gateway](https://docs.aws.amazon.com/apigateway/api-reference/).
  * [HAL-forms](https://rwcbook.github.io/hal-forms/).
  * [The Siren media type](https://github.com/kevinswiber/siren).
    * Example: [ZettaJS](https://github.com/zettajs/zetta/wiki/Client-API).
      * ["You Need an API for that Gadget"](https://www.youtube.com/watch?v=ogrHFkLIIAk) presentation.
  * [Collection+JSON](http://amundsen.com/media-types/collection/)
  * [JSON Home](https://mnot.github.io/I-D/json-home/)
  * [Podcast feed example](http://feeds.feedburner.com/se-radio?format=xml)
  * [schema.org](http://schema.org)
  * [JSON-LD basic concepts](https://json-ld.org/spec/latest/json-ld/#basic-concepts) 

* W5 - 19/3
  * Week 4 continuation.
  * [Chapter 6. Media Type Selection and Design](https://web.archive.org/web/20170716210048/http://chimera.labs.oreilly.com:80/books/1234000001708/ch06.html)
  * [The OpenAPI specification](https://www.openapis.org)
  * [A Visual Guide to What's New in ~~Swagger~~ OpenAPI 3.0.](https://blog.readme.io/an-example-filled-guide-to-swagger-3-2/)
  * [GraphQL](https://graphql.org/learn/)
  * [GitHub API v4](https://developer.github.com/v4/)
  * [Examples using GraphQL and the GitHub API](https://github.com/isel-leic-daw/1718v-public/tree/master/samples/http-requests)

* W6 - 26/3
  * Context for a real-world hypermedia based API - [The Enterprise Media Distribution Platform At The End Of This Book.](https://www.crummy.com/writing/speaking/2015-RESTFest/)  
  * REST (Representational State Transfer) Architectural Style.
    * [Roy Fielding PhD Thesis.](https://www.ics.uci.edu/~fielding/pubs/dissertation/top.htm)
    * [Principled Design of the Modern Web Architecture (journal paper).](https://www.ics.uci.edu/~taylor/documents/2002-REST-TOIT.pdf)
    * ["REST APIs must be hypertext-driven".](http://roy.gbiv.com/untangled/2008/rest-apis-must-be-hypertext-driven)
  * [HTTP Caching.](https://tools.ietf.org/html/rfc7234)
  * [Prefer header.](https://tools.ietf.org/html/rfc7240)
    
  
* Easter break
  * Project phase 1 delivery (7 April).

* W7 - 9/4
  * ES6 - promises, classes, destructuring, modules, transpilation, fetch.
  * [TC39 standardisation process](http://2ality.com/2015/11/tc39-process.html)
    * [TC39 proposals](https://github.com/tc39/proposals/blob/master/finished-proposals.md)
  * [Jest](https://facebook.github.io/jest/)
  * [StandardJS](https://standardjs.com/)
  * [Exploring JS](http://exploringjs.com/)
    * See: restructuring, spread and rest operators, string templates, classes, promises, and async-await 
  * [Using `fetch`](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch)
  * Modules
    * [CommonJS Modules](http://www.commonjs.org/specs/modules/1.0/)
    * ["Module Patterns"](https://leanpub.com/modulepatterns)

* W8 - 16/4
  * React - virtual DOM, components, elements, instances, JSX, component lifecycle.
  * [ReactJS Hello World](https://reactjs.org/docs/hello-world.html)

* W9 - 23/4
  * React - component lifecycle, components vs. instance vs. elements, application state management, examples.
  * [React Components, Elements, and Instances](https://reactjs.org/blog/2015/12/18/react-components-elements-and-instances.html).
  * [Update on Async Rendering](https://reactjs.org/blog/2018/03/27/update-on-async-rendering.html) - contains usage examples for the new lifecycle methods.
  * [Glossary of React terms](https://reactjs.org/docs/glossary.html).
  * Project phase 2 requirements.

* W10 - 30/4
  * Plan: the history API, client-side routing.
  * [Presentational and Container Components, by Dan Abramov](https://medium.com/@dan_abramov/smart-and-dumb-components-7ca2f9a7c7d0).
  * [Browser history API](https://developer.mozilla.org/en-US/docs/Web/API/History_API)
  * [React Router v4 documentation](https://reacttraining.com/react-router/web/guides/philosophy)
  * National holiday on Tuesday.

* W11 - 7/5
  * Plan: delegated authentication and the OIDC protocol, server-side implementation, client-side implementation.
  * [Cross Origin Resource Sharing](https://web.archive.org/web/20170717131440/http://chimera.labs.oreilly.com:80/books/1234000001708/ch15.html#_cross_origin_resource_sharing)

* W12 - 14/5
  * Wrap-up authentication and authorization
  * Laboratorial classes
  
* W13 - 21/5
  * Plan: running a Spring Boot application on a VM, environment provisioning, logging and monitoring.
  * Project phase 2 delivery (26 May)

* W14 - 28/5
  * Clustering and load balancing
  * nginx
    * [Beginner's Guide](http://nginx.org/en/docs/beginners_guide.html)
    * [HTTP load balancing](https://docs.nginx.com/nginx/admin-guide/load-balancer/http-load-balancer/)
  * Project phase 3 requirements.

* W15 - 4/6
  * Plan: labs and wrapping-up
  * Project phase 3 delivery (9 June)
  
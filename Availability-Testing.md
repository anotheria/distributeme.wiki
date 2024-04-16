DistributeMe comes with a set of availability testing utils which are realised by interceptors. 

## Why availability test?

DistributeMe provides a lot of feature to make your service never fail - routing, failover strategies, concurrency control and so on. However, how do you know they do what you think they do? And do you know how your system will really behave if a service if not their due to network failure or flipy cable. Another common scenario is a slow answering service, whether due garbage collection (full gc loops tend to eat up all cpu) or slow database or whatever you've got behind the service.

The availability testing utils and there to help you to tune your application to deal with such failures before they actually happen.

## How does it work
Current availability testing utils are  [Interceptors](Interceptors) which are added on client or server side, and modify service behavior transparently to your application.

## What is in the package
Currently there are two classes of availability testing interceptors, those configured by a config file and those configured by system properties. System properties may be easier to configure, but configuration files allow more complex scenarios, as well as change of the value in runtime, due to [ConfigureMe](http://www.configureme.org/) configuration reload features. All built-in interceptors are located in package org.distributeme.core.interceptor.availabilitytesting in distributeme-core module.

There are now following interceptors available:

| Interceptor Class Name | Purpose |
| -- | -- |
| ClientSideSlowDownByConfigurationInterceptor | Slows the request down on the client side. Target service and duration are configured by configuration file. |
| ClientSideSlowDownByPropertyInterceptor | Same as above, but configured by properties. |  
| ServerSideSlowDownByConfigurationInterceptor | Slows the request down on the client side. Target service and duration are configured by configuration file. |
| ServerSideSlowDownByPropertyInterceptor | Same as above, but configured by properties |  
| ServiceUnavailableByConfigurationInterceptor | Cancels all requests to the service with the service unavailable exception as if the service wouldn't run at all. |
| ServiceUnavailableByPropertyInterceptor | Same as above, but configured by properties.|  
| FlippingClientSideSlowDownByConfigurationInterceptor | Same as ClientSideSlowDownByConfigurationInterceptor but the interceptor only acts with a given chance. |
| FlippingServerSideSlowDownByConfigurationInterceptor | Same as ServerSideSlowDownByConfigurationInterceptor but the interceptor only acts with a given chance. |
| FlippingServiceUnavailableByConfigurationInterceptor | Same as ServiceUnavailableByConfigurationInterceptor but the interceptor only acts with a given chance. |






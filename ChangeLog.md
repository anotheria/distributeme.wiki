# DistributeMe ChangeLog

### 2.5.2 
* https://github.com/anotheria/distributeme/issues/25

### 2.5.1 - 2023-02-10
* https://github.com/anotheria/distributeme/pull/24

## 2.5.0 - 2023-01-12 
* Update dependencies to remove JAX-RS 
* Remove obsolete generators like WebService and JAX-RS.

## 2.4.0 - 2022-11-03
*  Updated moskito dependency to 3.0.0

## 2.3.10 - 2022-09-23
* Maintenance version, mainly removed checkstyle / spotbugs / PMD Warnings, especially in generated code. 

## 2.3.9 - 2022-07-14
* added configuration property to be able to provide a name when registering in central registry.
* made RemoveConsumerWrapper.ERROR_COUNT configurable
* added equals method to RemoteConsumerWrapper to prevent double event sending


## 2.3.8 - 2019-03-10
* Adjustments to moskito dynamic intervals, hence changing dependency to 2.9.1 and using LoggerUtil to support only and all configured intervals.
* Added monitorability to distributeme-registry and a specific dashboard.
* Added moskito-control-agent to distributeme.



# Configuration

## System properties

Following properties are supported by command line. System properties override file configuration.



Property | Meaning | Default
-- | -- | --
skipCentralRegistry | Don't use central registry, neither for registering, nor for lookup. Useful in p2p mode. | false
localRmiRegistryPort | Port on which local rmi registry should run | -
registryContainerHost | Host where central registry is running. This can also be configured via distributeme.json | -
registryContainerPort | Port where central registry is running. This can also be configured via distributeme.json | 9229
localRmiRegistryMinPort | Starting range for local registry. | 9250
localRmiRegistryMaxPort | Finishing range for local registry. Each service needs one port, which means that the default allows only 49 services on one host | 9299
serviceBindingPort | Binding port for the service. If not specified 0 is used, which is interpreted as random. Useful for firewalls. | 0

## Configuration file

It is possible to run distributeme with system properties only. However, if you run with configuration file (recommended) this is the minimal file you should have in your *CLASSPATH*.

´´´
{
        registryContainerHost: "127.0.0.1",
        registryContainerPort: 9229,
} 
´´´


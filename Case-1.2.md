## Case 1.2: Provider Availability with Weights. <a name="case1.2"></a>

The Case: A customer uses 2+ nodes, monitored by [PerfOps Monitoring Feature](https://panel.perfops.net/monitors). A user is directed to the node that has the best Monitor Uptime at a given point in time. If both Monitors are down returns random answer.

```typescript
const configuration = {
    /** List of  providers configuration*/
    providers: [
        {
            monitorId: (301 as TMonitor), // The ID of the Monitor that is created by user to monitor hostname
            cname: 'www.foo.com' // cname to pick as a result
        },
        {
            monitorId: (302 as TMonitor),
            cname: 'www.bar.com'
        },
        {
            monitorId: (303 as TMonitor),
            cname: 'www.baz.com'
        }
    ],
    defaultTtl: 20, // The DNS TTL to be applied to DNS responses in seconds.
    availabilityThreshold: 90 // The Board value for providers to compare with
};
/**
 * Returns index of highest number in array
 */
const getHighest = (array: number[]): number => array.indexOf(Math.max(...array));
/**
 * Picks item which highest value in property
 */
const getHighestByProperty = <T>(array: T[], property):T => array[getHighest(array.map(item => item[property]))];

function onRequest(req: IRequest, res: IResponse) {
    const { providers, defaultTtl, availabilityThreshold } = configuration;
    // Filter providers by monitor - check if the monitor is 'UP'
    const monitorFilteredProviders = providers.filter(
        (provider) => isMonitorOnline(provider.monitorId)
    );
    // If all monitors states are 'DOWN', choose random provider.
    if (monitorFilteredProviders.length === 0) {
        res.setAddr(providers[Math.floor(Math.random() * providers.length)].cname);
        res.setTTL(defaultTtl);
        return;
    }
    // Create array map with the performance data for each provider we have in the results list
    const perfProvidersData = monitorFilteredProviders.map(
        (provider) => ({
            provider,
            uptime: fetchMonitorUptime(provider.monitorId)
        })
    );
        // Set the response TTL to the defaultTtl, select the provider with the best (lowest) performance value
        // and set the response Address to the cname associated with that provider
    res.setAddr(getHighestByProperty(perfProvidersData, 'uptime').provider.cname);
    res.setTTL(defaultTtl);
    return;
}
```